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


## Dynamo + Grove 推理架构记录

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

#### DynamoGraphDeployment（用户入口）
- API Group: nvidia.com/v1alpha1
- 作用：用户定义推理服务

```bash
➜  dynamo kubectl get dgd -A
NAMESPACE   NAME          AGE
default     vllm-disagg   4m18s
```

#### PodCliqueSet（顶层逻辑单元）
- API Group: grove.io/v1alpha1
- 作用：统一管理所有组件生命周期
- 生成方式：由 Dynamo Controller 生成

```bash
$ kubectl get podcliquesets
NAME          AGE
vllm-disagg   13h
```

#### PodCliqueScalingGroup（协同扩缩组）
- API Group: grove.io/v1alpha1
- 作用：绑定 PodCliques，实现联动扩缩
- 命名规则：{graphName}-{index}-{roleName}

```bash
$ kubectl get podcliquescalinggroups
NAME                    AGE
vllm-disagg-0-prefill   13h
vllm-disagg-0-decode    13h
```

#### PodClique（角色+分组）(leader+worker)
- API Group: grove.io/v1alpha1
- 作用：定义具有相同角色的一组 Pods
- 命名规则：{graphName}-{index}-{roleName}-{index}-{roleName}-{ldr or wkr}
- 示例：
   - vllm-disagg-0-prefill-0-prefill-ldr
   - vllm-disagg-0-prefill-0-prefill-wkr
   - frontend 特殊：无 leader/worker 拆分，仅一个 PodClique

```bash
➜  dynamo kubectl get podcliques
NAME                                  AGE
vllm-disagg-0-decode-0-decode-ldr     2m57s
vllm-disagg-0-decode-0-decode-wkr     2m57s
vllm-disagg-0-decode-1-decode-ldr     2m57s
vllm-disagg-0-decode-1-decode-wkr     2m57s
vllm-disagg-0-frontend                2m57s
vllm-disagg-0-prefill-0-prefill-ldr   2m57s
vllm-disagg-0-prefill-0-prefill-wkr   2m57s
vllm-disagg-0-prefill-1-prefill-ldr   2m57s
vllm-disagg-0-prefill-1-prefill-wkr   2m57s
vllm-disagg-0-prefill-2-prefill-ldr   2m57s
vllm-disagg-0-prefill-2-prefill-wkr   2m57s
```

#### PodGang（调度单元）
- API Group: scheduler.grove.io/v1alpha1
- 作用：确保一组 Pods 同时调度成功（All-or-Nothing）
- 由谁创建：Grove Operator 将 PodCliques 转换为 PodGang


```bash
➜  dynamo kubectl get podgangs
NAME                      AGE
vllm-disagg-0             2m34s
vllm-disagg-0-decode-0    2m34s
vllm-disagg-0-prefill-0   2m34s
vllm-disagg-0-prefill-1   2m34s
```

#### Pod

```bash
default                   vllm-disagg-0-decode-0-decode-ldr-k2j4s                           0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-decode-0-decode-wkr-g85fr                           0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-decode-1-decode-ldr-48gs4                           0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-decode-1-decode-wkr-hk757                           0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-frontend-q2pfn                                      0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-0-prefill-ldr-kngcq                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-0-prefill-wkr-f26w4                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-0-prefill-wkr-jlwmb                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-1-prefill-ldr-9tsj6                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-1-prefill-wkr-8mzmh                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-1-prefill-wkr-sl5nb                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-2-prefill-ldr-hsk8h                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-2-prefill-wkr-4mztc                         0/1     SchedulingGated   0               132m
default                   vllm-disagg-0-prefill-2-prefill-wkr-8mrgk                         0/1     SchedulingGated   0               132m

```

<img src="https://github.com/user-attachments/assets/0851c6a6-8876-4598-ae1b-8d3235fea980" alt="tongyi-mermaid-2025-11-19-225741" width="300%">


## Kthena + Volcano 推理架构记录

```yaml
➜  kthena kubectl get pods -nkthena-system
NAME                                        READY   STATUS    RESTARTS        AGE
kthena-controller-manager-bfc68f8dd-ngfpq   1/1     Running   12 (2d6h ago)   5d2h
kthena-router-5dbd4cc74b-ptp4l              1/1     Running   15 (2d6h ago)   5d2h
➜  kthena kubectl get pods -nvolcano-system
NAME                                   READY   STATUS    RESTARTS   AGE
volcano-admission-65579b9fc4-pn4lm     1/1     Running   0          3m58s
volcano-controllers-76f4c4c88d-96pxp   1/1     Running   0          3m58s
volcano-scheduler-6497f47655-vzvsr     1/1     Running   0          3m58s
```

### PD 分离架构

```yaml
apiVersion: workload.serving.volcano.sh/v1alpha1
kind: ModelServing
metadata:
  name: vllm-sim-pd
  namespace: default
spec:
  schedulerName: volcano
  replicas: 2
  recoveryPolicy: ServingGroupRecreate
  template:
    restartGracePeriodSeconds: 60
    roles:
      - name: prefill
        replicas: 2
        entryTemplate:
          spec:
            containers:
              - name: llm-engine
                image: ghcr.io/llm-d/llm-d-inference-sim:latest
                imagePullPolicy: IfNotPresent
                args:
                  - "--v=4"
                  - "--port=8000"
                  - "--model=qwen2-7b"
                  - "--data-parallel-size=1"
                ports:
                  - containerPort: 8000
                env:
                  - name: DEPLOYMENT_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.labels['app']
                  - name: POD_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.name
                  - name: POD_NAMESPACE
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.namespace
                  - name: MY_POD_IP
                    valueFrom:
                      fieldRef:
                        fieldPath: status.podIP
                  - name: PYTHONHASHSEED
                    value: "1047"
                  - name: VLLM_SERVER_DEV_MODE
                    value: "1"
        workerReplicas: 0

      - name: decode
        replicas: 2
        entryTemplate:
          spec:
            containers:
              - name: llm-engine
                image: ghcr.io/llm-d/llm-d-inference-sim:latest
                imagePullPolicy: IfNotPresent
                args:
                  - "--v=4"
                  - "--port=8200"
                  - "--model=qwen2-7b"
                  - "--data-parallel-size=1"
                ports:
                  - containerPort: 8000
                env:
                  - name: DEPLOYMENT_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.labels['app']
                  - name: POD_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.name
                  - name: POD_NAMESPACE
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.namespace
                  - name: MY_POD_IP
                    valueFrom:
                      fieldRef:
                        fieldPath: status.podIP
                  - name: PYTHONHASHSEED
                    value: "1047"
                  - name: VLLM_SERVER_DEV_MODE
                    value: "1"
        workerReplicas: 0
```

```yaml
➜  kthena kubectl get modelserving
NAME          AGE
vllm-sim-pd   4m39s
➜  kthena kubectl get podgroups.scheduling.volcano.sh
NAME                                            STATUS    MINMEMBER   RUNNINGS   AGE
podgroup-f25ba237-e761-4254-85c2-09fbe8acf1ce   Running   1           8          4m43s
➜  kthena kubectl get pods
NAME                             READY   STATUS    RESTARTS   AGE
vllm-sim-pd-0-decode-0-0         1/1     Running   0          4m48s
vllm-sim-pd-0-decode-1-0         1/1     Running   0          4m48s
vllm-sim-pd-0-prefill-0-0        1/1     Running   0          4m48s
vllm-sim-pd-0-prefill-1-0        1/1     Running   0          4m48s
vllm-sim-pd-1-decode-0-0         1/1     Running   0          4m47s
vllm-sim-pd-1-decode-1-0         1/1     Running   0          4m47s
vllm-sim-pd-1-prefill-0-0        1/1     Running   0          4m48s
vllm-sim-pd-1-prefill-1-0        1/1     Running   0          4m48s
```

### PD 分离 + mulit node 架构

```yaml
apiVersion: workload.serving.volcano.sh/v1alpha1
kind: ModelServing
metadata:
  name: vllm-sim-pd
  namespace: default
spec:
  schedulerName: volcano
  replicas: 1
  recoveryPolicy: ServingGroupRecreate
  template:
    gangPolicy:
      minRoleReplicas:
        prefill: 2
        #decode: 2
    restartGracePeriodSeconds: 60
    roles:
      - name: prefill
        replicas: 1
        entryTemplate:
          spec:
            containers:
              - name: llm-engine
                image: ghcr.io/llm-d/llm-d-inference-sim:latest
                imagePullPolicy: IfNotPresent
                args:
                  - "--v=4"
                  - "--port=8000"
                  - "--model=qwen2-7b"
                  - "--data-parallel-size=1"
                ports:
                  - containerPort: 8000
                env:
                  - name: DEPLOYMENT_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.labels['app']
                  - name: POD_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.name
                  - name: POD_NAMESPACE
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.namespace
                  - name: MY_POD_IP
                    valueFrom:
                      fieldRef:
                        fieldPath: status.podIP
                  - name: PYTHONHASHSEED
                    value: "1047"
                  - name: VLLM_SERVER_DEV_MODE
                    value: "1"
        workerReplicas: 2
        workerTemplate:
          spec:
            containers:
              - name: llm-engine
                image: ghcr.io/llm-d/llm-d-inference-sim:latest
                imagePullPolicy: IfNotPresent
                args:
                  - "--v=4"
                  - "--port=8200"
                  - "--model=qwen2-7b"
                  - "--data-parallel-size=1"
                ports:
                  - containerPort: 8000
                env:
                  - name: DEPLOYMENT_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.labels['app']
                  - name: POD_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.name
                  - name: POD_NAMESPACE
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.namespace
                  - name: MY_POD_IP
                    valueFrom:
                      fieldRef:
                        fieldPath: status.podIP
                  - name: PYTHONHASHSEED
                    value: "1047"
                  - name: VLLM_SERVER_DEV_MODE
                    value: "1"

      - name: decode
        replicas: 2
        entryTemplate:
          spec:
            containers:
              - name: llm-engine
                image: ghcr.io/llm-d/llm-d-inference-sim:latest
                imagePullPolicy: IfNotPresent
                args:
                  - "--v=4"
                  - "--port=8200"
                  - "--model=qwen2-7b"
                  - "--data-parallel-size=1"
                ports:
                  - containerPort: 8000
                env:
                  - name: DEPLOYMENT_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.labels['app']
                  - name: POD_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.name
                  - name: POD_NAMESPACE
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.namespace
                  - name: MY_POD_IP
                    valueFrom:
                      fieldRef:
                        fieldPath: status.podIP
                  - name: PYTHONHASHSEED
                    value: "1047"
                  - name: VLLM_SERVER_DEV_MODE
                    value: "1"
        workerReplicas: 3
        workerTemplate:
          spec:
            containers:
              - name: llm-engine
                image: ghcr.io/llm-d/llm-d-inference-sim:latest
                imagePullPolicy: IfNotPresent
                args:
                  - "--v=4"
                  - "--port=8200"
                  - "--model=qwen2-7b"
                  - "--data-parallel-size=1"
                ports:
                  - containerPort: 8000
                env:
                  - name: DEPLOYMENT_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.labels['app']
                  - name: POD_NAME
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.name
                  - name: POD_NAMESPACE
                    valueFrom:
                      fieldRef:
                        fieldPath: metadata.namespace
                  - name: MY_POD_IP
                    valueFrom:
                      fieldRef:
                        fieldPath: status.podIP
                  - name: PYTHONHASHSEED
                    value: "1047"
                  - name: VLLM_SERVER_DEV_MODE
                    value: "1"
```


```bash
➜  kthena kubectl get pods
NAME                             READY   STATUS    RESTARTS   AGE
grove-operator-bdf6bd866-6bqbk   1/1     Running   0          2d11h
vllm-sim-pd-0-decode-0-0         1/1     Running   0          9s
vllm-sim-pd-0-decode-0-1         1/1     Running   0          9s
vllm-sim-pd-0-decode-0-2         1/1     Running   0          9s
vllm-sim-pd-0-decode-0-3         1/1     Running   0          9s
vllm-sim-pd-0-decode-1-0         1/1     Running   0          9s
vllm-sim-pd-0-decode-1-1         1/1     Running   0          9s
vllm-sim-pd-0-decode-1-2         1/1     Running   0          8s
vllm-sim-pd-0-decode-1-3         1/1     Running   0          8s
vllm-sim-pd-0-prefill-0-0        1/1     Running   0          9s
vllm-sim-pd-0-prefill-0-1        1/1     Running   0          9s
vllm-sim-pd-0-prefill-0-2        1/1     Running   0          9s
➜  kthena kubectl get podgroups.scheduling.volcano.sh
NAME            STATUS    MINMEMBER   RUNNINGS   AGE
vllm-sim-pd-0   Running   11          11         31s
➜  kthena kubectl get modelserving
NAME          AGE
vllm-sim-pd   5m3s
➜  kthena vi bb.yaml
➜  kthena kubectl delete -f bb.yaml
modelserving.workload.serving.volcano.sh "vllm-sim-pd" deleted
➜  kthena kubectl apply -f bb.yaml
modelserving.workload.serving.volcano.sh/vllm-sim-pd created
➜  kthena kubectl get podgroups.scheduling.volcano.sh -oyaml
apiVersion: v1
items:
- apiVersion: scheduling.volcano.sh/v1beta1
  kind: PodGroup
  metadata:
    annotations:
      scheduling.k8s.io/group-name: vllm-sim-pd-0
    creationTimestamp: "2025-11-22T02:47:48Z"
    generation: 7
    labels:
      modelserving.volcano.sh/group-name: vllm-sim-pd-0
      modelserving.volcano.sh/name: vllm-sim-pd
    name: vllm-sim-pd-0
    namespace: default
    ownerReferences:
    - apiVersion: workload.serving.volcano.sh/v1alpha1
      controller: true
      kind: ModelServing
      name: vllm-sim-pd
      uid: 0a0e0c09-3584-4c9e-9a4d-e549164798b3
    resourceVersion: "11830656"
    uid: 193b3fd6-cf2b-4b3a-b48b-4bbed8aef0c9
  spec:
    minMember: 11
    minResources: {}
    minTaskMember:
      decode-0: 4
      decode-1: 4
      prefill-0: 3
    queue: default
  status:
    conditions:
    - lastTransitionTime: "2025-11-22T02:47:48Z"
      message: '5/9 tasks in gang unschedulable: pod group is not ready, 11 minAvailable,
        3 Pending, 6 Bound; Pending: 3 Unschedulable'
      reason: NotEnoughResources
      status: "True"
      transitionID: 59f5cd59-40d2-4873-a5e7-98a679d0fcea
      type: Unschedulable
    - lastTransitionTime: "2025-11-22T02:47:54Z"
      reason: tasks in gang are ready to be scheduled
      status: "True"
      transitionID: aa34d063-8be3-40a4-8efb-13d6fae58709
      type: Scheduled
    phase: Running
    running: 11
kind: List
metadata:
  resourceVersion: ""
➜  kthena kubectl get podgroups.scheduling.volcano.sh
NAME            STATUS    MINMEMBER   RUNNINGS   AGE
vllm-sim-pd-0   Running   11          11         3m34s
```

<img width="1534" height="525" alt="image" src="https://github.com/user-attachments/assets/b6eb8866-180b-4b4c-bfc1-0418d40d5a44" />

<img width="563" height="227" alt="image" src="https://github.com/user-attachments/assets/e8b0ee6b-3958-43a8-8f0d-e3affeb4969b" />



## Reference

- [KAI-Scheduler Topology Aware Scheduling](https://github.com/NVIDIA/KAI-Scheduler/blob/main/docs/topology/README.md)
- [Multi-Level Topology Aware Scheduling](https://github.com/NVIDIA/KAI-Scheduler/blob/main/docs/topology/multilevel.md)