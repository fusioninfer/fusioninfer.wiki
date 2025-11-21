## ModelLoader examples:

### volcano-sh/kthena:

使用 initContainers 方式

定义了一个downloader镜像来下载模型，支持从 s3，pvc，下载，默认为 huggingface

优势：简单

缺点：没有共享下载下来的model

```yaml
initContainers:
  - name: downloader
    imagePullPolicy: IfNotPresent
    image: ghcr.io/kthena/downloader:latest
    args:
      - --source
      - Qwen/Qwen3-8B
      - --output-dir
      - /models/Qwen3-8B/
    volumeMounts:
      - name: models
        mountPath: /models
```

### 使用 ModelExpress + pvc 来下载:

在docker上的部署形式：使用docker-compose.yml来启动一个modelexpress服务

在k8s上的部署形式：使用后 端服务/微服务 方式 + pvc 来 cache model。使用默认的 **default StorageClass。**

缺点：部署好像需要GPU支持的k8s:[https://github.com/ai-dynamo/modelexpress/tree/main/examples/aggregated_k8s](https://github.com/ai-dynamo/modelexpress/tree/main/examples/aggregated_k8s)

### 使用fluid modelcaching:

使用方法：定义dataset + runtime

- dataset可选：1. 自己本地的HTTP/HTTPS服务，2. 本地 s3 服务。
- runtime： AlluxioRuntime

定义过后等待自动dataset和runtime绑定后自动生成与dataset同名的pvc

可以对dataset进行数据缓存预热，目的是快速将数据拉取到对应的runtime的缓存系统中，对服务的应用提供更大的访问带宽

数据预热完成后，直接使用与dataset同名的pvc即可。

缺点：如何集成huggingface?

- 只能通过写脚本或者创建一个专门下载的pod来通过huggingface下载之后再上传给自己的host或者s3上。

### 使用kserve model cache:

需要构建 local storage pv。

缺点：不支持分布式存储，如果在不同node上则不能cache model(个人理解)。和kserve强行绑定

### AIbrix方式：

AI Engine Runtime (由 python 构建的SDK) 使用 sidecar 模式，将下载模型等等功能放入 sidecar 容器中，然后控制平面可以通过暴露的 python app的 api 接口来进行模型的下载等功能。

缺点：较难实现，且与推理引擎强耦合