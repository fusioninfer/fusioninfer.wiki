Multi Node

FYI: https://docs.vllm.ai/en/v0.8.1/serving/distributed_serving.html

## 概念：

一、什么时候需要分布式推理？

判断原则：模型是否能放进 GPU 显存？

场景 | 是否需要分布式 | 推荐策略
-- | -- | --
模型 ≤ 单卡显存 | ❌ 不需要 | 单 GPU 推理
模型 > 单卡，但 ≤ 单机多卡总显存 | ✅ 需要 | Tensor Parallelism（张量并行）
模型 > 单机总显存 | ✅ 需要 | Tensor + Pipeline Parallelism（张量+流水线并行）

> 如果模型权重 + KV Cache 超过总可用GPU显存，就必须分布式。

二、分布式策略详解

1. Tensor Parallelism（张量并行）
适用：单节点多 GPU
原理：将模型的每一层（如 attention、FFN）按 tensor 维度切分到多个 GPU 上，同时计算
设置方式：
```bash
vllm serve model --tensor-parallel-size 4  # 用 4 张卡做张量并行
```
要求：GPU 数量最好能整除模型结构（否则效率低）
⚠️ 特殊情况：如果模型能在单机放下，但 GPU 数不能整除 → 改用 Pipeline Parallelism（见下文）

2. Pipeline Parallelism（流水线并行）
适用：跨节点 or 单机内非整除场景
原理：将模型按层切分（如前几层在 GPU0，后几层在 GPU1），不同 batch 在 pipeline 中流动
特点：
支持不均匀切分（uneven split）
通常与 Tensor Parallel 结合使用
示例配置（2 节点，每节点 8 GPU）：
```bash
vllm serve model \
  --tensor-parallel-size 8 \    # 每个节点内部做 8 路张量并行
  --pipeline-parallel-size 2    # 2 个节点之间做流水线并行
```
✅ 这样：每个“stage”是一个 8-GPU 的张量并行组，共 2 个 stage。

3. 纯张量并行跨节点（不推荐，除非网络极好）
```bash
vllm serve model --tensor-parallel-size 16  # 跨 2 节点共 16 卡做纯张量并行
```
风险：跨节点通信开销大，性能可能不如 TP+PP 混合
前提：有高速网络（如 InfiniBand + GPUDirect RDMA）

🖥️ 三、单节点部署（简单）
只需指定 --tensor-parallel-size：

```python

from vllm import LLM
llm = LLM("meta-llama/Llama-2-13b", tensor_parallel_size=4)
```
或启动 API 服务：
```bash
vllm serve meta-llama/Llama-2-13b --tensor-parallel-size 4
```
默认使用 Python multiprocessing，无需 Ray。

🌐 四、多节点部署（复杂，需集群）
步骤概览：
1️⃣ 启动 Ray 集群（通过 Docker）
使用官方脚本：examples/online_serving/run_cluster.sh
Head 节点（主控）：
```bash
bash run_cluster.sh vllm/vllm-openai <head_ip> --head /hf_cache -e VLLM_HOST_IP=<head_ip>
```
Worker 节点（工作节点）：
```bash
bash run_cluster.sh vllm/vllm-openai <head_ip> --worker /hf_cache -e VLLM_HOST_IP=<worker_ip>
```
⚠️ 所有节点必须：

- 能互相通过 IP 通信
- 模型路径一致（或使用共享存储）
- 环境一致（建议用同一 Docker 镜像）
2️⃣ 进入容器，验证集群
```bash
docker exec -it node /bin/bash
ray status          # 查看节点状态
ray list nodes      # 确认所有 GPU 被识别
```
3️⃣ 启动 vLLM 服务（自动利用整个集群）
```bash
vllm serve /model/path \
  --tensor-parallel-size 8 \
  --pipeline-parallel-size 2
```


## Dynamo + Grove 解耦推理架构记录

Grove + Dynamo 控制面组件

```yaml
➜  dynamo kubectl get pods | grep grove
grove-operator-bdf6bd866-kc54m              1/1     Running   4 (14h ago)   6d14h
➜  dynamo kubectl get pods -ndynamo-kubernetes
NAME                                                              READY   STATUS    RESTARTS      AGE
dynamo-platform-dynamo-operator-controller-manager-f79f5b5pfpqt   2/2     Running   2 (14h ago)   16h
dynamo-platform-etcd-0                                            1/1     Running   1 (14h ago)   16h
dynamo-platform-nats-0                                            2/2     Running   2 (14h ago)   16h
```

可以本地测试 Demo: 

```yaml
apiVersion: nvidia.com/v1alpha1
kind: DynamoGraphDeployment
metadata:
  name: vllm-disagg
spec:
  services:
    Frontend: # 
      dynamoNamespace: vllm-disagg
      componentType: frontend
      replicas: 1
      extraPodSpec:
        mainContainer:
          image: busybox:latest
          command:
            - "/bin/sh"
            - "-c"
          args:
            - "while true; do sleep 8000; done"
          ports:
            - containerPort: 8000
    decode:
      dynamoNamespace: vllm-disagg
      componentType: worker
      replicas: 2   # 两个完整 Decode 实例
      multinode:    # 多节点推理 (1个leader+1个worker)
        nodeCount: 2
      extraPodSpec:
        mainContainer:
          image: ghcr.io/llm-d/llm-d-inference-sim:latest
          command: ["./app/llm-d-inference-sim"]
          args:
            - "--v=4"
            - "--port=8000"
            - "--model=qwen2-7b"
            - "--data-parallel-size=1"
          ports:
            - containerPort: 8000
    prefill:
      dynamoNamespace: vllm-disagg
      componentType: worker
      replicas: 3 # 三个完整 Prefill 实例
      multinode:  # 多节点推理 (1个leader+2个worker)
        nodeCount: 3
      extraPodSpec:
        mainContainer:
          image: ghcr.io/llm-d/llm-d-inference-sim:latest
          command: ["./app/llm-d-inference-sim"]
          args:
            - "--v=4"
            - "--port=8000"
            - "--model=qwen2-7b"
            - "--data-parallel-size=1"
          ports:
            - containerPort: 8000

```

## Reference

- [KAI-Scheduler Topology Aware Scheduling](https://github.com/NVIDIA/KAI-Scheduler/blob/main/docs/topology/README.md)
- [Multi-Level Topology Aware Scheduling](https://github.com/NVIDIA/KAI-Scheduler/blob/main/docs/topology/multilevel.md)