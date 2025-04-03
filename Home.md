# 🚀 Kubernetes-MCP 项目开发文档

## 📌 项目概述

✨ Kubernetes-MCP 是一个使用 Go 语言开发的 Model Context Protocol (MCP) 服务器实现，旨在通过 MCP 协议与 Kubernetes 集群进行交互。它允许兼容 MCP 的客户端（如大语言模型）通过定义的工具（Tools）和提示词（Prompts）来执行 Kubernetes 操作、查询集群状态、获取资源指标以及进行日志分析。

## 🏗️ 系统架构

系统采用模块化设计，主要由以下核心组件构成：

### 📊 核心组件

🔹 **MCP 服务器 (pkg/server)**

- 基于 `github.com/mark3labs/mcp-go` 实现 MCP 协议。
- 支持两种传输方式：标准输入/输出 (`stdio`) 和服务器发送事件 (`sse`)。
- 处理客户端的 `CallToolRequest`, `GetPromptRequest` 等请求。
- 注册和调度由 Handler 提供的工具和提示词。
- 集成 CORS 中间件 (`pkg/middlewares`) 和健康检查端点 (`pkg/health`)。

🔹 **处理程序框架 (pkg/handlers)**

- 定义了核心接口 (`ToolHandler`, `ResourceHandler`, `NamespaceHandler`, `HandlerFactory`, `HandlerProvider`) (`pkg/handlers/interfaces`)。
- 使用工厂模式 (`HandlerFactoryImpl` in `pkg/handlers/handler_factory.go`) 创建不同类型的 Handler 实例。
- 提供者模式 (`HandlerProviderImpl` in `pkg/handlers/provider.go`) 集中管理和注册所有 Handler。
- 基础 Handler 实现 (`pkg/handlers/base`) 提供了通用的资源操作逻辑和结构，具体 API 组的 Handler 通过组合复用基础功能。
- 分层处理不同 API 组的资源 (`pkg/handlers/apis/*`)、通用工具 (`pkg/handlers/tool`)、提示词 (`pkg/handlers/prompt`) 和指标 (`pkg/handlers/metrics`)。

🔹 **Kubernetes 客户端适配 (pkg/client/kubernetes)**

- 封装了 `controller-runtime/pkg/client` (面向对象操作) 和 `k8s.io/client-go` (Clientset, DynamicClient, DiscoveryClient, MetricsClient)。
- 提供统一的 `Client` 接口来访问各种 Kubernetes 客户端功能。
- 处理 `kubeconfig` 加载和集群内配置。

🔹 **工具与提示词注册 (pkg/handlers/\* -> Register)**

- 各 Handler 实现 `Register` 方法，使用 `server.AddTool` 和 `server.AddPrompt` 将功能注册到 MCP 服务器。
- 工具定义了名称、描述和参数（使用 `mcp.NewTool`, `mcp.WithString`, `mcp.WithNumber` 等）。
- 提示词定义了名称、描述和参数（使用 `mcp.NewPrompt`, `mcp.WithArgument` 等）。

🔹 **数据模型 (pkg/models)**

- 定义了 API 响应（如节点列表、Pod 日志、指标、日志分析结果）、内部数据结构（如资源描述、指标信息）和提示词模板。

🔹 **通用工具 (pkg/utils)**

- 提供日志分析、指标计算、时间格式化、字符串处理等辅助功能。

### 🔄 数据流

1. **工具调用:** 客户端请求 → MCP 服务器 → 工具调度 → 匹配的 ToolHandler → Kubernetes 客户端 → Kubernetes API → 结果格式化 → MCP 服务器 → 客户端响应
2. **提示词获取:** 客户端请求 → MCP 服务器 → 提示词调度 → 匹配的 PromptHandler → 生成提示词模板 → MCP 服务器 → 客户端响应

## 📁 代码组织

项目采用标准 Go 项目结构：

```
kubernetes-mcp/
├── cmd/                        # 命令行入口
│   └── kubernetes-mcp/         # 主应用程序
│       ├── app/                # Cobra 命令定义 (root, server, version)
│       └── main.go             # 程序入口 (初始化配置、日志、客户端，执行Cobra命令)
├── pkg/                        # 业务逻辑和库代码
│   ├── client/                 # Kubernetes 客户端封装
│   │   └── kubernetes/
│   ├── config/                 # 配置定义 (Config struct)
│   ├── handlers/               # MCP 工具和提示词处理器
│   │   ├── apis/               # 按 Kubernetes API 组组织的资源处理器
│   │   │   ├── v1/             # 核心 API 组 (Pod, Service, Node, Namespace 等)
│   │   │   ├── apps/v1/        # 应用 API 组 (Deployment, StatefulSet 等)
│   │   │   ├── batch/v1/       # 批处理 API 组 (Job, CronJob)
│   │   │   ├── networking/v1/  # 网络 API 组 (Ingress, NetworkPolicy)
│   │   │   ├── rbac/v1/        # RBAC API 组 (Role, RoleBinding 等)
│   │   │   ├── storage/v1/     # 存储 API 组 (StorageClass)
│   │   │   ├── policy/v1beta1/ # 策略 API 组 (PodSecurityPolicy 等)
│   │   │   ├── apiextensions/v1/ # API 扩展 (CustomResourceDefinition)
│   │   │   └── autoscaling/v1/ # 自动伸缩 (HorizontalPodAutoscaler)
│   │   ├── base/               # 基础 Handler 和 ResourceHandler 实现
│   │   ├── interfaces/         # Handler 相关接口定义
│   │   ├── metrics/            # 指标相关 Handler
│   │   ├── prompt/             # 提示词相关 Handler
│   │   ├── tool/               # 通用工具 Handler (集群信息、搜索、应用清单等)
│   │   ├── handler_factory.go  # Handler 工厂实现
│   │   └── provider.go         # Handler 提供者实现
│   ├── health/                 # 健康检查服务
│   ├── logger/                 # 日志接口和 Zap 实现
│   ├── middlewares/            # HTTP 中间件 (如 CORS)
│   ├── models/                 # 数据模型 (API 响应, 内部结构)
│   ├── server/                 # MCP 服务器实现 (stdio, sse) 和工厂
│   └── utils/                  # 通用工具函数 (日志分析, 指标, 时间, 字符串等)
├── deploy/                     # 部署相关文件
│   ├── docker/                 # Dockerfile 和相关 Makefile
│   └── kubernetes/             # Kubernetes 清单 (Namespace, RBAC, Deployment, Service, Kustomize)
├── README.md                   # 项目说明 (英文)
└── README_ZH.md                # 项目说明 (中文)
```

## 💻 核心接口设计

项目定义了一系列接口实现功能分离和扩展 (`pkg/handlers/interfaces/interfaces.go`)：

### 🔌 ToolHandler 接口

所有处理程序的基础接口：

Go

```
type ToolHandler interface {
    // Handle 处理工具请求
    Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)

    // Register 注册工具到MCP服务器
    Register(server *server.MCPServer)

    // GetScope 返回处理程序的作用域（集群或命名空间）
    GetScope() ResourceScope

    // GetAPIGroup 返回处理程序的API组
    GetAPIGroup() APIGroup
}
```

### 🔌 ResourceHandler 接口

资源操作处理程序接口，继承自 `ToolHandler`：

Go

```
type ResourceHandler interface {
    ToolHandler

    // ListResources 列出资源
    ListResources(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)

    // GetResource 获取资源
    GetResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)

    // DescribeResource 详细描述资源
    DescribeResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)

    // CreateResource 创建资源
    CreateResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)

    // UpdateResource 更新资源
    UpdateResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)

    // DeleteResource 删除资源
    DeleteResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
}
```

### 🔌 NamespaceHandler 接口

处理命名空间特定操作的接口，继承自 `ToolHandler`：

Go

```
type NamespaceHandler interface {
	ToolHandler

	// ListNamespaces 列出命名空间
	ListNamespaces(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
}
```

### 🔌 HandlerFactory 接口

处理程序工厂接口，用于创建各种 Handler 实例：

Go

```
type HandlerFactory interface {
    CreateCoreHandler() ResourceHandler
    CreateAppsHandler() ResourceHandler
    CreateBatchHandler() ResourceHandler
    CreateNetworkingHandler() ResourceHandler
    CreateStorageHandler() ResourceHandler
    CreateRbacHandler() ResourceHandler
    CreatePolicyHandler() ResourceHandler
    CreateApiExtensionsHandler() ResourceHandler
    CreateAutoscalingHandler() ResourceHandler
    CreateNamespaceHandler() NamespaceHandler // 注意返回类型
    CreateNodeHandler() ToolHandler         // 注意返回类型
    CreateUtilityHandler() ToolHandler      // 注意返回类型
    CreatePromptHandler() ToolHandler       // 注意返回类型
    CreateMetricsHandler() ToolHandler      // 注意返回类型
}
```

### 🔌 HandlerProvider 接口

提供所有 Handler 实例并负责注册它们：

Go

```
type HandlerProvider interface {
    GetHandlers() []ToolHandler
    RegisterAllHandlers(server *server.MCPServer)
}
```

### 🔌 BaseResourceHandler 接口

定义资源处理器的基础实现，供具体的 API 组 Handler 组合使用：

Go

```
type BaseResourceHandler interface {
	ResourceHandler // 继承了 ResourceHandler 的所有方法
	GetResourcePrefix() string
	GetNamespaceWithDefault(incomingNamespace string) string
}
```

## 🧩 设计模式应用

### 🏭 工厂模式 (Factory Pattern)

用于创建不同类型的 Handler 实例，解耦 Handler 的创建逻辑。

- **实现:** `pkg/handlers/handler_factory.go` 中的 `HandlerFactoryImpl`。
- **使用:** `pkg/handlers/provider.go` 中的 `NewHandlerProvider` 使用工厂创建所有需要的 Handler。

Go

```
// 工厂实现
func NewHandlerFactory(client kubernetes.Client) interfaces.HandlerFactory {
    return &HandlerFactoryImpl{
        client: client,
    }
}

// 创建方法示例
func (f *HandlerFactoryImpl) CreateAppsHandler() interfaces.ResourceHandler {
    return appsv1.NewResourceHandler(f.client)
}

// 在 Provider 中使用工厂
func NewHandlerProvider() interfaces.HandlerProvider {
    k8sClient := kubernetes.GetClient()
    factory := NewHandlerFactory(k8sClient)
    handlers := []interfaces.ToolHandler{
        factory.CreateCoreHandler(),
        factory.CreateAppsHandler(),
        // ... 其他 Handler
        factory.CreateUtilityHandler(),
        factory.CreatePromptHandler(),
        factory.CreateMetricsHandler(),
    }
    // ...
}
```

**优势:**

- 统一 Handler 创建入口。
- 隐藏具体 Handler 的创建细节。
- 易于添加新的 Handler 类型。

### 🧱 组合模式 (Composition Pattern)

通过组合 `base.Handler` 和 `interfaces.BaseResourceHandler` 来复用通用的 Handler 功能和资源操作逻辑，而不是使用深层继承。

- **实现:** `pkg/handlers/base/resource_handler.go` 定义了可组合的 `ResourceHandler`。具体的 API 组 Handler (如 `pkg/handlers/apis/apps/v1/resources.go`) 嵌入 `base.Handler` 并持有 `interfaces.BaseResourceHandler` 的实例（通常是 `base.ResourceHandler` 的指针）。

Go

```
// pkg/handlers/apis/apps/v1/resources.go
type ResourceHandlerImpl struct {
	handler     base.Handler // 嵌入基础 Handler 获取通用字段如 Client, Log
	baseHandler interfaces.BaseResourceHandler // 持有基础资源操作逻辑
}

func NewResourceHandler(client kubernetes.Client) interfaces.ResourceHandler {
	baseHandler := base.NewHandler(client, interfaces.NamespaceScope, interfaces.AppsAPIGroup)
	// 创建基础资源处理器实例，并传递 baseHandler
	baseResourceHandler := base.NewResourceHandlerPtr(baseHandler, "APPS")
	return &ResourceHandlerImpl{
		handler:     baseHandler,
		baseHandler: baseResourceHandler, // 组合基础资源操作
	}
}

// Handle 方法委托给 baseHandler，除非需要特殊处理
func (h *ResourceHandlerImpl) Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
	// 可以添加 Apps 特定的逻辑或直接调用基础实现
	if request.Method == fmt.Sprintf("LIST_%s_RESOURCES", h.baseHandler.GetResourcePrefix()) {
        // Apps Handler 特殊实现了 ListResources
		return h.ListResources(ctx, request)
	}
	return h.baseHandler.Handle(ctx, request) // 委托给基础实现
}

// 其他 ResourceHandler 方法直接委托
func (h *ResourceHandlerImpl) GetResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
	return h.baseHandler.GetResource(ctx, request)
}
// ... 其他方法类似 ...
```

**优势:**

- 避免了复杂的继承层次。
- 提高了代码的灵活性和可维护性。
- 更容易复用和组合不同的功能模块。

### 💉 依赖注入 (Dependency Injection)

通过构造函数将依赖项（如 `kubernetes.Client`）注入到需要它的组件中（如 Handler、Factory）。

- **实现:** 各个 `New...` 函数（如 `NewHandlerFactory`, `NewResourceHandler`）接受依赖作为参数。

Go

```
// pkg/handlers/handler_factory.go
func NewHandlerFactory(client kubernetes.Client) interfaces.HandlerFactory { // client 被注入
    return &HandlerFactoryImpl{
        client: client,
    }
}

// pkg/handlers/base/base.go
func NewHandler(client kubernetes.Client, scope interfaces.ResourceScope, group interfaces.APIGroup) Handler { // client 被注入
    return Handler{
        Client: client,
        Log:    logger.GetLogger(),
        Scope:  scope,
        Group:  group,
    }
}
```

**优势:**

- 降低了组件之间的耦合度。
- 提高了代码的可测试性（可以注入 mock 依赖）。
- 使得配置和依赖管理更加清晰。

## 🔧 功能实现

### 🛠️ 资源操作工具

项目实现了对多个 Kubernetes API 组的资源进行管理的工具，通常包括 `LIST`, `GET`, `DESCRIBE`, `CREATE`, `UPDATE`, `DELETE` 操作。

#### 覆盖的 API 组 (基于 `pkg/handlers/apis/*`)

- 核心 (v1):

	 Pod, Service, ConfigMap, Secret, Namespace, Node 等。

	- 特殊操作：`GET_POD_LOGS`, `ANALYZE_POD_LOGS`, `LIST_NAMESPACES`, `LIST_NODES`。

- 应用 (apps/v1):

	 Deployment, StatefulSet, DaemonSet, ReplicaSet。

	- 特殊操作：`LIST_APPS_RESOURCES` 提供更详细的列表信息。

- **批处理 (batch/v1):** Job, CronJob。

- **网络 (networking.k8s.io/v1):** Ingress, NetworkPolicy。

- **RBAC (rbac.authorization.k8s.io/v1):** Role, RoleBinding, ClusterRole, ClusterRoleBinding。

- **存储 (storage.k8s.io/v1):** StorageClass, VolumeAttachment。

- **策略 (policy/v1beta1):** PodSecurityPolicy, PodDisruptionBudget。

- **API 扩展 (apiextensions.k8s.io/v1):** CustomResourceDefinition。

- **自动扩缩容 (autoscaling/v1):** HorizontalPodAutoscaler。

### 🔧 通用工具 (pkg/handlers/tool)

提供了独立于特定 API 组的通用 Kubernetes 管理功能：

Go

```
// pkg/handlers/tool/utility_handler.go
const (
    GET_CLUSTER_INFO  = "GET_CLUSTER_INFO"  // 获取集群版本信息
    GET_API_RESOURCES = "GET_API_RESOURCES" // 获取集群支持的 API 资源列表
    SEARCH_RESOURCES  = "SEARCH_RESOURCES"  // 跨命名空间和类型搜索资源
    EXPLAIN_RESOURCE  = "EXPLAIN_RESOURCE"  // 解释资源结构 (类似 kubectl explain)
    APPLY_MANIFEST    = "APPLY_MANIFEST"    // 应用 YAML 清单 (类似 kubectl apply)
    VALIDATE_MANIFEST = "VALIDATE_MANIFEST" // 验证 YAML 清单格式和 API 是否存在
    DIFF_MANIFEST     = "DIFF_MANIFEST"     // 比较 YAML 清单与集群中现有资源的差异
    GET_EVENTS        = "GET_EVENTS"        // 获取特定资源的事件
)
```

### 📊 指标工具 (pkg/handlers/metrics)

提供了获取 Kubernetes 资源指标的功能：

Go

```
// pkg/handlers/metrics/metrics_handler.go
const (
    GET_NODE_METRICS     = "GET_NODE_METRICS"     // 获取节点资源使用指标 (CPU, Memory)
    GET_POD_METRICS      = "GET_POD_METRICS"      // 获取 Pod 及其容器的资源使用指标
    GET_RESOURCE_METRICS = "GET_RESOURCE_METRICS" // 获取集群或命名空间的总体资源使用情况 (CPU, Memory, Pods)
    GET_TOP_CONSUMERS    = "GET_TOP_CONSUMERS"    // 获取资源消耗最高的 Pod 列表 (按 CPU 或 Memory)
)
```

这些指标工具支持排序 (`sortBy`)、过滤 (`fieldSelector`, `labelSelector`) 和限制数量 (`limit`)。

### 📝 提示词系统 (pkg/handlers/prompt)

提供预定义的提示词模板，用于指导 AI 客户端生成特定类型的请求或执行特定任务：

Go

```
// pkg/handlers/prompt/prompt_handler.go
const (
    KUBERNETES_YAML_PROMPT    = "KUBERNETES_YAML_PROMPT"    // 指导生成 Kubernetes YAML
    KUBERNETES_QUERY_PROMPT   = "KUBERNETES_QUERY_PROMPT"   // 指导执行 Kubernetes 操作
    TROUBLESHOOT_PODS_PROMPT  = "TROUBLESHOOT_PODS_PROMPT"  // 指导 Pod 问题排查
    TROUBLESHOOT_NODES_PROMPT = "TROUBLESHOOT_NODES_PROMPT" // 指导节点问题排查
    TROUBLESHOOT_NET_PROMPT   = "TROUBLESHOOT_NETWORK_PROMPT" // 指导网络问题排查
)
```

同时，这些提示词也被注册为工具，可以直接调用以获取其 JSON 模板。

### 📈 日志分析 (pkg/handlers/apis/v1/resources.go & pkg/utils/log_analyzer.go)

- `GET_POD_LOGS`: 获取指定 Pod 的日志内容，支持行数限制、时间戳、历史实例等选项。
- `ANALYZE_POD_LOGS`: 分析指定 Pod 的日志，识别错误/警告数量、常见错误模式、时间分布、状态码等，并以结构化 JSON 格式返回结果。支持自定义错误匹配模式。

## 📝 工具注册机制

每个 Handler 通过在其 `Register` 方法中调用 `server.AddTool` 或 `server.AddPrompt` 来向 MCP 服务器注册其功能。

Go

```
// pkg/handlers/base/resource_handler.go (示例)
func (h *ResourceHandler) Register(server *server.MCPServer) {
    prefix := h.resourcePrefix
    h.Log.Info("Registering resource handlers", "prefix", prefix)

    // 注册列出资源工具
    server.AddTool(mcp.NewTool(fmt.Sprintf("LIST_%s_RESOURCES", prefix), // 工具名称，如 LIST_CORE_RESOURCES
        mcp.WithDescription(fmt.Sprintf("List %s resources", h.Group)), // 工具描述
        mcp.WithString("kind", mcp.Required()),                        // 定义必需的字符串参数 kind
        mcp.WithString("apiVersion", mcp.Required()),                   // 定义必需的字符串参数 apiVersion
        mcp.WithString("namespace", mcp.DefaultString("default")),    // 定义可选的字符串参数 namespace，默认值为 "default"
        mcp.WithString("labelSelector"),                               // 定义可选的字符串参数 labelSelector
    ), h.ListResources) // 关联的处理函数

    // 注册获取资源工具 (GET_CORE_RESOURCE)
    server.AddTool(mcp.NewTool(fmt.Sprintf("GET_%s_RESOURCE", prefix),
        // ... 参数定义 ...
    ), h.GetResource)

    // ... 注册其他 CRUD 工具 ...
}

// pkg/handlers/prompt/prompt_handler.go (示例)
func (h *PromptHandler) Register(s *server.MCPServer) {
    s.AddPrompt(mcp.NewPrompt(KUBERNETES_YAML_PROMPT, // 提示词名称
        mcp.WithPromptDescription("生成Kubernetes YAML资源清单"), // 提示词描述
        mcp.WithArgument("resource_type", mcp.RequiredArgument()), // 定义必需参数
        mcp.WithArgument("name", mcp.RequiredArgument()),          // 定义必需参数
        mcp.WithArgument("namespace"),                            // 定义可选参数
    ), h.KubernetesYAMLPrompt) // 关联的处理函数

    // 同时注册为 Tool 以便获取模板
    s.AddTool(mcp.NewTool(KUBERNETES_YAML_PROMPT,
       // ... 工具参数定义 ...
    ), h.handleKubernetesYAMLPrompt) // 关联的处理函数
}
```

`HandlerProvider` (`pkg/handlers/provider.go`) 负责调用所有已配置 Handler 的 `Register` 方法。

## 🖥️ 服务器实现 (pkg/server)

项目支持两种服务模式，通过 `server.Factory` 创建：

1. **标准输入/输出模式 (`stdio`)**

	- 适用于 CLI 或简单集成场景。
	- MCP 消息通过进程的标准输入和标准输出进行交换。
	- 通过 `server.ServeStdio(mcpServer)` 启动。

	Go

	```
	// pkg/cmd/kubernetes-mcp/app/server.go (逻辑简化)
	cfg.Transport = "stdio"
	handlerProvider := handlers.NewHandlerProvider()
	serverFactory := server.NewServerFactory(handlerProvider)
	mcpSrv, err := serverFactory.CreateServer(cfg) // 创建 stdioServer 实例
	if err == nil {
	    mcpSrv.Start() // 内部调用 server.ServeStdio
	}
	```

2. **服务器发送事件模式 (`sse`)**

	- 适用于 Web 客户端或其他需要 HTTP 长连接的场景。
	- 通过 HTTP SSE 协议与客户端通信。
	- 支持配置端口、健康检查端口、基础 URL 和 CORS。
	- 使用 `server.NewSSEServer` 创建，并通过其 `Start` 方法启动 HTTP 服务器。
	- 集成了 CORS 中间件 (`pkg/middlewares`) 和健康检查端点 (`/healthz`, `/readyz`) (`pkg/health`)。

	Go

	```
	// pkg/cmd/kubernetes-mcp/app/server.go (逻辑简化)
	cfg.Transport = "sse"
	log := logger.GetLogger()
	health.StartHealthServer(cfg.HealthPort, log) // 启动独立的健康检查服务器
	
	handlerProvider := handlers.NewHandlerProvider()
	serverFactory := server.NewServerFactory(handlerProvider)
	mcpSrv, err := serverFactory.CreateServer(cfg) // 创建 sseServer 实例
	if err == nil {
	    health.SetReady() // 标记服务为就绪
	    mcpSrv.Start()    // 内部调用 sseServer.Start 启动主 SSE 服务器
	}
	```

## 📚 开发指南

### 🔍 添加新 API 组支持

假设要添加一个新的 API 组 `example.com/v1alpha1`，包含资源 `MyResource`。

1. **定义常量:** 在 `pkg/handlers/interfaces/interfaces.go` 中添加新的 `APIGroup` 常量。

	Go

	```
	const (
	    // ... 现有 API 组 ...
	    ExampleAPIGroup APIGroup = "example.com" // 定义组名
	)
	```

2. **创建 Handler 实现:** 在 `pkg/handlers/apis/` 下创建新目录 `example/v1alpha1/`，并添加 `resources.go` 文件。

	Go

	```
	// pkg/handlers/apis/example/v1alpha1/resources.go
	package v1alpha1
	
	import (
	    // ... imports ...
	    "[github.com/hsn0918/kubernetes-mcp/pkg/handlers/base](https://www.google.com/search?q=https://github.com/hsn0918/kubernetes-mcp/pkg/handlers/base)"
	    "[github.com/hsn0918/kubernetes-mcp/pkg/handlers/interfaces](https://www.google.com/search?q=https://github.com/hsn0918/kubernetes-mcp/pkg/handlers/interfaces)"
	)
	
	type ResourceHandlerImpl struct {
	    handler     base.Handler
	    baseHandler interfaces.BaseResourceHandler
	}
	
	var _ interfaces.ResourceHandler = &ResourceHandlerImpl{}
	
	func NewResourceHandler(client kubernetes.Client) interfaces.ResourceHandler {
	    // 指定作用域 (NamespaceScope 或 ClusterScope) 和 API 组常量
	    baseHandler := base.NewHandler(client, interfaces.NamespaceScope, interfaces.ExampleAPIGroup)
	    // 指定资源前缀，用于生成工具名称 (如 LIST_EXAMPLE_RESOURCES)
	    baseResourceHandler := base.NewResourceHandlerPtr(baseHandler, "EXAMPLE")
	    return &ResourceHandlerImpl{
	        handler:     baseHandler,
	        baseHandler: baseResourceHandler,
	    }
	}
	
	// --- 实现 ResourceHandler 接口 ---
	// 通常直接委托给 baseHandler 即可，除非需要特殊处理
	
	func (h *ResourceHandlerImpl) Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
	    return h.baseHandler.Handle(ctx, request)
	}
	
	func (h *ResourceHandlerImpl) Register(server *server.MCPServer) {
	    h.baseHandler.Register(server)
	    // 如果有特定于此 API 组的额外工具，在此处注册
	}
	// ... 实现或委托 GetScope, GetAPIGroup, ListResources, GetResource 等方法 ...
	 func (h *ResourceHandlerImpl) GetScope() interfaces.ResourceScope { return h.handler.GetScope() }
	 func (h *ResourceHandlerImpl) GetAPIGroup() interfaces.APIGroup { return h.handler.GetAPIGroup() }
	 func (h *ResourceHandlerImpl) ListResources(ctx context.Context, req mcp.CallToolRequest) (*mcp.CallToolResult, error) { return h.baseHandler.ListResources(ctx, req) }
	 func (h *ResourceHandlerImpl) GetResource(ctx context.Context, req mcp.CallToolRequest) (*mcp.CallToolResult, error) { return h.baseHandler.GetResource(ctx, req) }
	 func (h *ResourceHandlerImpl) DescribeResource(ctx context.Context, req mcp.CallToolRequest) (*mcp.CallToolResult, error) { return h.baseHandler.DescribeResource(ctx, req) }
	 func (h *ResourceHandlerImpl) CreateResource(ctx context.Context, req mcp.CallToolRequest) (*mcp.CallToolResult, error) { return h.baseHandler.CreateResource(ctx, req) }
	 func (h *ResourceHandlerImpl) UpdateResource(ctx context.Context, req mcp.CallToolRequest) (*mcp.CallToolResult, error) { return h.baseHandler.UpdateResource(ctx, req) }
	 func (h *ResourceHandlerImpl) DeleteResource(ctx context.Context, req mcp.CallToolRequest) (*mcp.CallToolResult, error) { return h.baseHandler.DeleteResource(ctx, req) }
	```

3. **更新 HandlerFactory:**

	- 在 

		```
		pkg/handlers/interfaces/interfaces.go
		```

		 的 

		```
		HandlerFactory
		```

		 接口中添加创建方法。

		Go

		```
		type HandlerFactory interface {
		    // ... 现有方法 ...
		    CreateExampleHandler() ResourceHandler // 添加新方法
		}
		```

	- 在 

		```
		pkg/handlers/handler_factory.go
		```

		 的 

		```
		HandlerFactoryImpl
		```

		 中实现该方法。

		Go

		```
		import examplev1alpha1 "[github.com/hsn0918/kubernetes-mcp/pkg/handlers/apis/example/v1alpha1](https://www.google.com/search?q=https://github.com/hsn0918/kubernetes-mcp/pkg/handlers/apis/example/v1alpha1)"
		
		func (f *HandlerFactoryImpl) CreateExampleHandler() interfaces.ResourceHandler {
		    return examplev1alpha1.NewResourceHandler(f.client)
		}
		```

4. **注册 Handler:** 在 `pkg/handlers/provider.go` 的 `NewHandlerProvider` 函数中，使用工厂创建并添加新的 Handler 到 `handlers` 切片中。

	Go

	```
	func NewHandlerProvider() interfaces.HandlerProvider {
	    // ... k8sClient, factory ...
	    handlers := []interfaces.ToolHandler{
	        // ... 现有 Handler ...
	        factory.CreateExampleHandler(), // 添加新的 Handler
	    }
	    // ...
	    return &HandlerProviderImpl{ handlers: handlers }
	}
	```

### 🔍 添加新工具 (例如添加到通用工具)

假设要添加一个名为 `GET_SERVER_TIME` 的新工具到 `UtilityHandler` (`pkg/handlers/tool`)。

1. **定义常量:** 在 `pkg/handlers/tool/utility_handler.go` 中添加工具名称常量。

	Go

	```
	const (
	    // ... 现有工具 ...
	    GET_SERVER_TIME = "GET_SERVER_TIME"
	)
	```

2. **实现处理方法:** 在 `UtilityHandler` 结构体中添加处理该工具逻辑的方法。

	Go

	```
	// pkg/handlers/tool/utility_handler.go
	func (h *UtilityHandler) GetServerTime(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
	    h.Log.Info("Getting server time")
	    currentTime := time.Now().Format(time.RFC3339)
	    return &mcp.CallToolResult{
	        Content: []mcp.Content{
	            mcp.TextContent{
	                Type: "text",
	                Text: fmt.Sprintf("Server current time: %s", currentTime),
	            },
	        },
	    }, nil
	}
	```

3. **注册工具:** 在 `UtilityHandler` 的 `Register` 方法中，使用 `server.AddTool` 注册新工具。

	Go

	```
	// pkg/handlers/tool/utility_handler.go
	func (h *UtilityHandler) Register(server *server.MCPServer) {
	    // ... 注册现有工具 ...
	
	    // 注册获取服务器时间工具
	    server.AddTool(mcp.NewTool(GET_SERVER_TIME,
	        mcp.WithDescription("Get the current time of the MCP server"),
	        // 此工具不需要额外参数
	    ), h.GetServerTime) // 关联处理函数
	}
	```

4. **更新 Handle 方法:** 在 `UtilityHandler` 的 `Handle` 方法中，添加对新工具的分发逻辑。

	Go

	```
	// pkg/handlers/tool/utility_handler.go
	func (h *UtilityHandler) Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
	    switch request.Method {
	    // ... 现有 case ...
	    case GET_SERVER_TIME: // 添加新 case
	        return h.GetServerTime(ctx, request)
	    default:
	        return utils.NewErrorToolResult(fmt.Sprintf("unknown utility method: %s", request.Method)), nil
	    }
	}
	```

## 🚀 部署说明

### 📋 环境要求

- Go 1.24 或更高版本 (参考 `README.md`)
- Kubernetes 集群访问权限（通过 `kubeconfig` 文件或集群内服务账户）
- (可选) Docker 用于构建镜像
- (可选) `make` 用于执行 `deploy/Makefile` 中的命令
- (可选) `kubectl` 和 `kustomize` 用于 Kubernetes 部署

### 🔧 构建与运行 (本地)

Bash

```
# 克隆仓库
git clone [https://github.com/HSn0918/kubernetes-mcp.git](https://github.com/HSn0918/kubernetes-mcp.git)
cd kubernetes-mcp

# 构建二进制文件 (假设根目录有 Makefile 或使用标准 go build)
# 方式一: 使用 Makefile (如果存在)
# make build

# 方式二: 直接使用 go build
go build -o ./bin/kubernetes-mcp ./cmd/kubernetes-mcp

# 运行服务器 (stdio 模式)
./bin/kubernetes-mcp server transport stdio --log-level=debug

# 运行服务器 (sse 模式)
./bin/kubernetes-mcp server transport sse --port=8080 --health-port=8081 --allow-origins="*" --log-level=info

# 指定 kubeconfig 文件
./bin/kubernetes-mcp server transport sse --kubeconfig=/path/to/your/kubeconfig

# 查看版本
./bin/kubernetes-mcp version
```

### 🐳 Docker 部署

参考 `deploy/docker/Makefile` 和 `deploy/README.md`。

Bash

```
# 进入部署目录
cd deploy

# 构建本地 Docker 镜像 (使用 docker/Makefile)
make docker-build # 或者: cd docker && make build

# 运行 Docker 容器 (stdio 模式, 挂载本地 kubeconfig)
docker run -v ${HOME}/.kube:/root/.kube --rm -i hsn0918/kubernetes-mcp:latest server transport stdio

# 运行 Docker 容器 (sse 模式, 映射端口, 挂载本地 kubeconfig)
docker run -p 8080:8080 -p 8081:8081 -v ${HOME}/.kube:/root/.kube --rm hsn0918/kubernetes-mcp:latest server transport sse --port=8080 --health-port=8081 --allow-origins="*" --base-url="http://<your-host-ip>:8080"

# 构建并推送多架构镜像 (需要配置 Docker Hub 登录和 buildx)
# DOCKER_IMAGE_NAME=yourdockerhub/repo make docker-buildx-push
```

### ☸️ Kubernetes 部署

参考 `deploy/kubernetes/` 目录和 `deploy/README.md`。

Bash

```
# 进入部署目录
cd deploy

# 方式一: 使用 all-in-one 清单 (需要修改 ConfigMap 中的 base-url)
kubectl apply -f kubernetes/all-in-one.yaml

# 方式二: 使用 Kustomize (推荐)
# (可选) 修改 kustomization.yaml 或 overlay (如果需要)
# (可选) 修改 kubernetes/01-namespace-config.yaml 中的 ConfigMap
kubectl apply -k kubernetes/

# 查看部署状态
kubectl get all -n mcp-system

# 卸载
# kubectl delete -f kubernetes/all-in-one.yaml
# 或者
# kubectl delete -k kubernetes/
```

**注意:** 在 Kubernetes 部署中，通常会使用 ServiceAccount (`kubernetes-mcp-sa`) 和 RBAC 规则 (`kubernetes/02-rbac.yaml`) 来授予 Pod 访问 Kubernetes API 的权限，而不是挂载 `kubeconfig`。部署清单中已包含这些配置。需要确保 RBAC 规则授予了应用所需的所有权限。

## ✅ 最佳实践

1. **模块化设计:** 将功能拆分为独立的 Handler，职责清晰。
2. **接口抽象:** 广泛使用接口 (`ToolHandler`, `ResourceHandler`, `Client` 等) 实现解耦和可测试性。
3. **组合优于继承:** 使用 Go 的组合特性复用基础 Handler 功能。
4. **依赖注入:** 通过构造函数传递依赖（如 K8s Client），便于管理和测试。
5. **参数验证:** 在 Handler 方法开始处验证来自 `mcp.CallToolRequest.Params` 的参数。
6. **错误处理:** 使用 `utils.NewErrorToolResult` 返回格式化的错误信息给 MCP 客户端，并在服务器端记录详细错误。
7. **结构化日志:** 使用 `zap` 等结构化日志库记录上下文信息 (`log.Info("message", "key1", value1, ...)`).
8. **配置管理:** 使用 `ConfigMap` 管理 Kubernetes 部署中的配置 (`pkg/config`, `deploy/kubernetes/01-namespace-config.yaml`)。
9. **健康检查:** 实现 `/healthz` (存活) 和 `/readyz` (就绪) 端点 (`pkg/health`)，配合 Kubernetes 的 livenessProbe 和 readinessProbe。

## 🔮 未来规划

1. **扩展 API 组支持:** 添加对更多 CRD 或 Kubernetes API 组的支持。
2. **高级查询与过滤:** 在 `LIST` 和 `SEARCH` 工具中实现更复杂的查询逻辑（如 JSONPath 过滤）。
3. **事件驱动:** 实现 Kubernetes 事件监听，并可能通过 MCP 推送给客户端。
4. **安全性增强:** 添加更细粒度的认证和授权机制（可能与 MCP 协议本身或外部系统集成）。
5. **资源可视化辅助:** 提供工具或数据格式，帮助 AI 客户端理解和绘制资源关系图。
6. **增强的诊断工具:** 开发更多自动化的故障排查工具和提示词。
7. **可观察性:** 集成 OpenTelemetry 或 Prometheus 指标，提供更丰富的应用监控。