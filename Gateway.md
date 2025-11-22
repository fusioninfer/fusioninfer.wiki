## Gateway API Inference Extension

Gateway API Inference Extension 是一个官方的 Kubernetes-sigs 项目，目标是优化在 k8s 上部署 AI Workload 的使用体验。

<img width="902" height="457" alt="image" src="https://github.com/user-attachments/assets/3ab217fe-6d17-4cb4-ac15-de50665f674e" />

Gateway API Inference Extension 引入了 两个推理场景的 API CRD `InferencePool` `InferenceObjective`, ，每个资源对应生成式 AI 服务流程中的特定用户角色：

资源 | 对应角色 | 职责
-- | -- | --
InferencePool | AI 平台工程师（Inference Platform Engineer） | 管理模型后端实例池与路由扩展
InferenceObjective | AI 应用开发者 / 调度策略设计者 | 定义单次推理请求的调度目标（如低延迟、高吞吐、特定 LoRA）

### InferencePool（推理池）
定义
InferencePool 表示一组推理的 Pods，以及用于向其路由请求的扩展组件（如 Endpoint Picker）。
在 Gateway API 模型中的定位
- 它被视为一种 “后端”（backend）资源。
- 可以使用 InferencePool 替代 Service。

### InferenceObjective（推理目标）
定义
InferenceObjective 表示单次推理请求的调度目标或期望属性。

关键特性
- 一个请求关联一个 InferenceObjective
- 同一个 InferencePool 可被多个不同 InferenceObjective 的请求使用
  - 例如：同一组 Llama-3 实例，既可服务“低延迟聊天”请求，也可服务“高吞吐批量摘要”请求

场景 | InferenceObjective 示例
-- | --
低延迟在线推理 | { priority: high, maxLatency: 200ms }
批处理任务 | { priority: low, costOptimized: true }
使用特定 LoRA 适配器 | { requiredAdapters: ["finance-lora-v1"] }
需要前缀缓存复用 | { requirePrefixCache: true }

> 工作方式
> 当请求到达网关时：
> 1. 网关（或 BBR）解析出请求的 InferenceObjective
> 2. 将该目标传递给 InferencePool 绑定的 Endpoint Picker
> 3. EPP 根据 端点能力 + 请求目标，选择最优实例

### 请求处理流程（Request Flow）

<img width="802" height="751" alt="image" src="https://github.com/user-attachments/assets/b97c9baf-2274-4329-8726-c863859826ce" />

以一个 OpenAI API 请求为例：
1. 网关匹配路由
  - 基于 Gateway + HTTPRoute / AIGatewayRoute 规则
  - 确定请求应转发至某个 InferencePool (后端Backend)
2. 调用 Endpoint Picker (EPP)
  - 网关将请求上下文（含模型名，可能由 BBR 从 body 提取）发送给 EPP
3. EPP 查询实时指标
  - 从 InferencePool 中的候选端点收集 Metrics & Capabilities
  - （指标拉取可异步进行，依赖缓存或推送机制）
4. EPP 返回最优实例
  - 例如：vllm-pod-7b-5f8d9.namespace.svc:8000
5. 网关转发请求
  - 将请求精准路由至选定最优实例，完成推理请求


## Envoy AI Gateway with InferencePool

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/44040f6e-cd94-42db-967b-2db459056731" />


### 工作原理：两种集成方式
Envoy AI Gateway 支持通过以下两种方式集成 EPP：

### 方式一：HTTPRoute + InferencePool（适用于简单场景）
对于基础推理任务，可直接使用标准 Gateway API 的 HTTPRoute 资源，配合 InferencePool 自定义资源（CRD）。这种方式配置简单，提供基本的智能路由与自动负载均衡。

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/5360641e-96d5-4800-9f4b-6e1880483da6" />

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: inference-pool-with-httproute
  namespace: default
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: inference-pool-with-httproute
      namespace: default
  rules:
    - backendRefs:
        # 关连 InferencePool 对象
        - group: inference.networking.k8s.io
          kind: InferencePool
          name: vllm-llama3-8b-instruct
          namespace: default
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
      timeouts:
        request: 60s
```

### 方式二：AIGatewayRoute + InferencePool
若需更强大的 AI 特定功能（如多模型路由、Token 限流、细粒度可观测性），请使用 Envoy AI Gateway 提供的自定义资源 AIGatewayRoute。

<img width="902" height="457" alt="image" src="https://github.com/user-attachments/assets/4f9fbcd2-46b0-484a-813a-c2bc740c4b23" />

```yaml
apiVersion: aigateway.envoyproxy.io/v1alpha1
kind: AIGatewayRoute
metadata:
  name: inference-pool-with-aigwroute
  namespace: default
spec:
  targetRefs:
    - name: inference-pool-with-aigwroute
      kind: Gateway
      group: gateway.networking.k8s.io
  rules:
    - matches:
        - headers:
            - type: Exact
              name: x-ai-eg-model
              value: meta-llama/Llama-3.1-8B-Instruct
      backendRefs:
        - group: inference.networking.k8s.io
          kind: InferencePool
          name: vllm-llama3-8b-instruct
    - matches:
        - headers:
            - type: Exact
              name: x-ai-eg-model
              value: mistral:latest
      backendRefs:
        - group: inference.networking.k8s.io
          kind: InferencePool
          name: mistral
    - matches:
        - headers:
            - type: Exact
              name: x-ai-eg-model
              value: some-cool-self-hosted-model
      backendRefs:
        - name: envoy-ai-gateway-basic-testupstream
```

- [Envoy AI Gateway Example](https://github.com/envoyproxy/ai-gateway/tree/main/examples/inference-pool)
- [Aibrix integration Example](https://github.com/googs1025/aibrix/tree/ai-gateway/samples/ai-gateway-integration)

### 模式一：HTTPRoute + InferencePool
<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/96af67ac-682c-4374-95a4-77d433d78a65" />

流程简化说明：
1. 客户端发送请求（通常已携带模型标识头，如 x-ai-model: llama-3）
2. Envoy 触发 Router-level ExtProc
3. 直接调用 EPP 选择端点
4. 注入 x-gateway-destination-endpoint 头
5. 转发至后端，返回响应

### 模式二：AIGatewayRoute + InferencePool
<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/53d7958f-6e36-480c-a114-5333da72d84d" />


详细流程说明：
1. 客户端发送 OpenAI 格式请求（如 {"model": "llama-3", "messages": [...]}）
2. Envoy Proxy 接收请求，触发 Router-level ExtProc（路由层外部处理）
3. AI Gateway External Processor：
  - 从请求体中 提取模型名称（如 llama-3）
  - 调用 Endpoint Picker Provider (EPP)
4. EPP：
  - 查询所有候选端点的实时指标（KV 缓存、队列长度等）
  - 选择最优端点
  - 返回目标地址（如 pod-123.namespace.svc.cluster.local:8000）
5. 外部处理器将结果注入请求头：x-gateway-destination-endpoint: <selected-endpoint>
6. 触发 Upstream-level ExtProc（上游层外部处理），进行：
  - 请求转换（如添加认证头、修改路径）
  - Token 使用量预估
7. 限流服务检查是否超出配额（基于 Token 数）
8. 若通过，则将请求 转发至选定的后端
9. 响应返回时，添加使用量元数据（如实际消耗 Token 数）

## PD 分离 

### llm-d 方案

#### 请求处理流程（Request Flow）

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/31d067b8-9026-4862-9bd4-8ee426a08880" />

- The client sends an inference request to the Ingress Gateway (IGW).
- The Gateway forwards the request to the EPP scheduler for endpoint selection.
- EPP runs a two-phase scheduling cycle:
  - First, it selects a Decode (D) Pod using the decode profile.
  - Then, it decides—based on prompt length, prefix cache hit rate, and the pdThreshold—whether a Prefill (P) Pod is needed.
  - If needed, it runs the prefill profile to select a P pod.
- EPP returns only the D pod’s endpoint to the Gateway but injects the P pod’s address (if selected) into the HTTP header x-prefiller-host-port via the PrefillHeaderHandler PreRequest plugin.
- The Gateway forwards the request to the D node’s sidecar.
- The sidecar (or the inference server itself, if P/D orchestration is built-in):
  - Checks for the x-prefiller-host-port header.
  - If present, it first contacts the P pod to perform prefill (e.g., with max_output_tokens=1) and retrieves the KV cache info.
  - Then, it forwards the full request (now enriched with prefill results) to the local Decode pod.
- The Decode pod generates the final response and returns it through the sidecar → gateway → client.

#### 组件关系

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/b49af41c-d76d-4b8f-88fc-8ff654c962b0" />

Reference: [Disaggregated Prefill/Decode Inference Serving in llm-d](https://github.com/llm-d/llm-d-inference-scheduler/blob/main/docs/dp.md#diagram)

## Precise KV Cache-Aware Routing

### llm-d-kv-cache-manager

#### KV Events Examples

https://github.com/llm-d/llm-d-kv-cache-manager/tree/main/examples/kv_events

##### Offline
```bash
go run -ldflags="-extldflags '-L$(pwd)/lib'" examples/kv_events/offline/main.go

I1109 22:57:35.782957   71692 main.go:56] "Starting KV Events Pool Example"
I1109 22:57:35.783571   71692 indexer.go:70] "NewKVCacheIndexer config" blockSize=256
I1109 22:57:35.783716   71692 main.go:113] "Created Indexer"
I1109 22:57:35.783722   71692 main.go:116] "Started Indexer" model="bert-base-uncased"
I1109 22:57:35.783761   71692 events.go:99] "Creating events pool" config={"zmqEndpoint":"tcp://*:5557","topicFilter":"kv@","concurrency":4}
I1109 22:57:35.784066   71692 pool.go:98] "Starting sharded event processing pool" workers=4
I1109 22:57:35.784080   71692 main.go:69] "Events pool started and listening for ZMQ messages"
I1109 22:57:35.784084   71692 publisher.go:97] "Creating ZMQ publisher (simulating vLLM engines)" endpoint="tcp://localhost:5557"
I1109 22:57:35.784316   71692 publisher.go:104] "ZMQ publisher created successfully"
I1109 22:57:35.784410   71692 main.go:124] "@@@ Starting KV Events Demo" model="bert-base-uncased"
I1109 22:57:35.785165   71692 zmq_subscriber.go:94] "Bound subscriber socket" logger="zmq-subscriber" endpoint="tcp://*:5557"
Successfully downloaded /var/folders/nv/z0qs8q8n0253wr64dgszlp880000gp/T/huggingface-tokenizer-2657414786/tokenizer.json
Successfully downloaded /var/folders/nv/z0qs8q8n0253wr64dgszlp880000gp/T/huggingface-tokenizer-2657414786/vocab.txt
I1109 22:57:37.129633   71692 main.go:131] "@@@ Initial pod scores (should be empty)" pods={}
I1109 22:57:37.129655   71692 events.go:34] "@@@ Simulating vLLM engine publishing BlockStored events..."
I1109 22:57:37.129760   71692 publisher.go:81] "Published event batch" topic="kv@vllm-pod1@bert-base-uncased" seq=1
I1109 22:57:37.129768   71692 events.go:55] "@@@ Published BlockStored event" topic="kv@vllm-pod1@bert-base-uncased" blocks=3
I1109 22:57:38.130855   71692 events.go:61] "@@@ Waiting for events to be processed..."
I1109 22:57:41.132448   71692 main.go:144] "@@@ Pod scores after BlockStored events" pods={"vllm-pod1":4}
I1109 22:57:41.132520   71692 events.go:69] "@@@ Simulating vLLM engine removing some blocks..."
I1109 22:57:41.132710   71692 publisher.go:81] "Published event batch" topic="kv@vllm-pod1@bert-base-uncased" seq=2
I1109 22:57:41.132745   71692 events.go:86] "@@@ Published BlockRemoved event" topic="kv@vllm-pod1@bert-base-uncased" blocks=2
I1109 22:57:44.134235   71692 main.go:157] "@@@ Final pod scores after BlockRemoved events" pods={"vllm-pod1":2}
I1109 22:57:44.134278   71692 main.go:159] "Events demo completed. Pool continues listening for more events..."
I1109 22:57:44.134285   71692 main.go:160] "Press Ctrl+C to shutdown"
```

### 适配 FusionInfer 方案

* 如果紧急，可以用手动的方式适配，手动创建 InferencePool 等等 yaml 
* 部署自动化，可以有个类似 modelRouter controller 当 Inference Serving 启动时，把 InferencePool EPP 等等 CRD 创建好

- 单实例模式：直接创建 HTTPRoute + service 模式
- PD分离模式：使用 GIE 这套方案


### 补充 EPP 细节

##### API 资源关系图

##### 关键关系

| 关系 | 说明 |
|------|------|
| `HTTPRoute.backendRef -> InferencePool` | 将标准 Gateway API 的路由规则指向一个推理服务池。 |
| `InferencePool.endpointPickerRef -> Service` | 指定由哪个 Service 提供 EPP。 |
| `InferencePool.selector.label -> Inference Pods` | 通过标签选择器关联到一组后端 Pod。 |
| `InferenceObjective.reference -> InferencePool` | 定义调度目标，影响 EPP 的决策。 |

<img width="902" height="457" alt="whiteboard_exported_image (4)" src="https://github.com/user-attachments/assets/5b5b3ce8-4fe5-4950-8bee-e33eb95fa3b2" />

#### 架构概览

各组件之间的交互关系

| 层级 | 组件 | 作用 |
|------|------|------|
| **客户端层** | Client | 发起请求 |
| **网关层** | Gateway (Envoy) | 接收请求，支持 ext-proc 扩展 |
| **扩展层** | BBR + EPP | 提供模型路由与智能调度能力 |
| **控制面资源** | InferencePool, InferenceObjective | 定义后端服务池与调度策略 |
| **后端层** | Model Server Pods | 实际运行模型的计算节点 |

1. **请求流**：
   - Client → Gateway → BBR → EPP → Model Server Pod

2. **配置流**：
   - `HTTPRoute` 引用 `InferencePool`
   - `InferencePool` 通过 `selector.label` 关联到实际的 `Inference Pods`
   - `InferenceObjective` 定义调度目标（如最小延迟），被 EPP 监听

3. **控制流**：
   - EPP 通过 `watch` 动态感知 `InferencePool` 和 `InferenceObjective` 的变化
   - BBR 和 EPP 都通过 `ext-proc gRPC stream` 与 Gateway 通信

<img width="902" height="457" alt="whiteboard_exported_image (3)" src="https://github.com/user-attachments/assets/17de46b4-672e-4a7f-a3a4-68d32036351b" />


展示一个推理请求从客户端发起，到最终被后端 Model Server 处理并返回响应的完整时间线。

### 组件职责

| 组件 | 职责 |
|------|------|
| **Client** | 发起 OpenAI 兼容 API 请求（如 `/v1/completions`）。 |
| **Gateway/Envoy** | 网关代理，接收请求，并通过 ext-proc 协议将请求转发给扩展组件。 |
| **BBR ExtProc** | Body-Based Router，解析请求体中的 `model` 字段，添加 `X-Gateway-Model-Name` 头部。 |
| **StreamingServer** | EPP 的 gRPC 服务入口，接收来自 Gateway 的 `ProcessingRequest`。 |
| **Director** | 请求调度协调器，负责调用 Scheduler 并管理上下文。 |
| **Scheduler** | 核心调度逻辑，执行“Filter → Score → Pick”三阶段算法。 |
| **Datastore** | 缓存层，提供 InferenceObjective 和 Pod 指标信息。 |
| **Model Server Pod** | 实际运行模型推理服务（如 vLLM、Triton）的后端实例。 |

### 🔄 流程详解

1. **客户端发起请求**
   ```http
   POST /v1/completions
   {
     "model": "llama-2"
   }
   ```

2. **Gateway 调用 BBR**
   - Gateway 将请求发送给 `BBR ExtProc`。
   - BBR 解析请求体，提取 `model` 值，并向请求头中添加：
     ```
     X-Gateway-Model-Name: llama-2
     ```

3. **Gateway 匹配 HTTPRoute**
   - 使用新增的 `X-Gateway-Model-Name` 头部匹配对应的 `HTTPRoute` 规则。

4. **Gateway 调用 EPP**
   - Gateway 通过 `ext-proc gRPC stream` 将请求转发给 `StreamingServer`。

5. **EPP 内部调度**
   - `Director` 收到请求，查询：
     - `InferenceObjective`（调度目标）
     - `PodList`（所有候选 Pod 及其指标）
   - `Scheduler` 执行三阶段调度：
     - **Filter**: 过滤不健康的 Pod 或资源不足的 Pod。
     - **Score**: 根据 KV 缓存利用率、队列深度、LoRA 亲和性等打分。
     - **Pick**: 选择得分最高的 Pod。

6. **转发请求**
   - `Director` 返回选中的 Pod。
   - Gateway 将原始请求 **直接转发** 到该 Pod。

7. **响应返回**
   - 后端 Pod 处理完成，返回响应。
   - Gateway 将响应返回给客户端。

<img width="902" height="750" alt="whiteboard_exported_image (6)" src="https://github.com/user-attachments/assets/7cc746a9-0c58-457d-83b3-53a60a0327a1" />

#### EPP 内部组件结构图（EPP Internal Architecture）

深入解析 `Endpoint Picker Proxy`（EPP）进程内部的模块划分与数据流。

##### 主要组件

| 组件 | 位置 | 作用 |
|------|------|------|
| **main()** | `cmd/epp/main.go` | 启动入口 |
| **Runner** | `pkg/epp/runner/runner.go` | 启动所有子系统 |
| **gRPC Server** | 三个独立服务 | 提供 ext-proc、健康检查、指标接口 |
| **控制器** | `controllers/` | 监控并同步 CRD 状态 |
| **Datastore** | `datastore.go` | 缓存 CRD 和 Pod 指标 |
| **Director** | `director.go` | 请求处理协调器 |
| **Scheduler** | `scheduler.go` | 执行调度算法 |
| **Plugin Registry** | `plugins/` | 插件化架构，支持可插拔的 Filter/Scorer/Picker |

### 数据流与控制流

1. **启动流程**：
   - `main()` → `Runner` → 启动 gRPC Server + 控制器

2. **控制器流程**：
   - `Reconciler` 监听 `InferencePool`, `InferenceObjective`, `Pod` 变化
   - 更新 `Datastore` 中的状态缓存

3. **请求处理流程**：
   - `ExtProc Server` 接收请求 → `StreamingServer` → `Director` → `Scheduler` → `Plugin Registry`

4. **插件流程**：
   - **Filters**: 过滤候选 Pod
   - **Scorers**: 为 Pod 打分（如 KV 缓存利用率）
   - **Pickers**: 最终选择最优 Pod


<img width="902" height="800" alt="whiteboard_exported_image (5)" src="https://github.com/user-attachments/assets/331c5462-931a-465d-ae72-cb7ad0d5d830" />


