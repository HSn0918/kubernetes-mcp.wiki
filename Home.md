
# 🚀 Kubernetes-MCP 项目开发文档

## 📌 项目概述

✨ Kubernetes-MCP 是一个基于 Model Capable Protocol (MCP) 的 Kubernetes 集群管理工具，使用 Go 语言开发，通过实现 MCP 协议，允许大语言模型等 AI 客户端直接执行 Kubernetes 相关操作。项目提供标准化接口，支持对各种 Kubernetes 资源的全面管理功能。

## 🏗️ 系统架构

系统采用模块化设计，主要由以下核心组件构成：

### 📊 核心组件

🔹 **MCP 服务器**
- 实现 Model Capable Protocol 协议
- 支持多种传输方式（stdio、sse）
- 处理客户端请求和响应
- 注册和调用工具方法

🔹 **处理程序框架**
- 统一的处理程序接口
- 基于工厂模式的处理程序创建
- 组合式设计，实现功能复用
- 分层处理不同 API 组资源

🔹 **Kubernetes 客户端适配**
- 封装 controller-runtime 客户端
- 提供统一的资源操作接口
- 处理配置和认证

🔹 **工具注册与管理**
- 注册各类操作为 MCP 工具
- 参数校验和类型转换
- 响应格式化

### 🔄 数据流

客户端请求 → MCP 服务器 → 工具调度 → 资源处理程序 → Kubernetes 客户端 → Kubernetes API 服务器

## 📁 代码组织

项目采用标准 Go 项目结构：

```
kubernetes-mcp/
├── cmd/                    # 命令行入口
│   └── kubernetes-mcp/     # 主应用程序
│       ├── app/            # 应用程序核心
│       └── main.go         # 程序入口
├── pkg/                    # 业务逻辑包
│   ├── client/             # Kubernetes 客户端
│   ├── config/             # 配置管理
│   ├── handlers/           # 工具处理程序
│   │   ├── apis/           # API 资源处理程序
│   │   │   ├── v1/         # 核心 API 组
│   │   │   ├── apps/       # 应用 API 组
│   │   │   └── ...         # 其他 API 组
│   │   ├── base/           # 基础处理程序
│   │   ├── interfaces/     # 接口定义
│   │   └── provider.go     # 处理程序提供者
│   ├── health/             # 健康检查
│   ├── logger/             # 日志工具
│   ├── models/             # 数据模型
│   ├── server/             # 服务器实现
│   └── utils/              # 通用工具
└── internal/               # 内部实现
```

## 💻 核心接口设计

项目定义了一系列接口实现功能分离和扩展：

### 🔌 ToolHandler 接口

所有处理程序的基础接口：

```go
type ToolHandler interface {
    // 处理工具请求
    Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
    
    // 注册工具到MCP服务器
    Register(server *server.MCPServer)
    
    // 返回处理程序的作用域（集群或命名空间）
    GetScope() ResourceScope
    
    // 返回处理程序的API组
    GetAPIGroup() APIGroup
}
```

### 🔌 ResourceHandler 接口

资源操作处理程序接口：

```go
type ResourceHandler interface {
    ToolHandler
    
    // 列出资源
    ListResources(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
    
    // 获取资源
    GetResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
    
    // 详细描述资源
    DescribeResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
    
    // 创建资源
    CreateResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
    
    // 更新资源
    UpdateResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
    
    // 删除资源
    DeleteResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
}
```

### 🔌 HandlerFactory 接口

处理程序工厂接口：

```go
type HandlerFactory interface {
    // 创建核心资源处理程序
    CreateCoreHandler() ResourceHandler
    
    // 创建应用资源处理程序
    CreateAppsHandler() ResourceHandler
    
    // 创建批处理资源处理程序
    CreateBatchHandler() ResourceHandler
    
    // ... 其他API组处理程序
    
    // 创建通用工具处理程序
    CreateUtilityHandler() ToolHandler
}
```

## 🧩 设计模式应用

### 🏭 工厂模式

用于创建各种处理程序：

```go
// 工厂实现
func NewHandlerFactory(client client.KubernetesClient) interfaces.HandlerFactory {
    return &HandlerFactoryImpl{
        client: client,
    }
}

// 创建方法示例
func (f *HandlerFactoryImpl) CreateCoreHandler() interfaces.ResourceHandler {
    return corev1.NewResourceHandler(f.client)
}
```

优势：
- 统一创建接口
- 隐藏实现细节
- 便于扩展和测试

### 🧱 组合模式

通过组合而非继承实现功能复用：

```go
// 资源处理程序实现
type ResourceHandlerImpl struct {
    handler     base.Handler
    baseHandler interfaces.BaseResourceHandler
}

// 通过组合复用基础功能
func (h *ResourceHandlerImpl) GetResource(...) (...) {
    return h.baseHandler.GetResource(...)
}
```

优势：
- 避免深层继承
- 灵活组装功能
- 简化维护

### 💉 依赖注入

通过构造函数注入依赖：

```go
// 注入客户端
func NewResourceHandler(client client.KubernetesClient) interfaces.ResourceHandler {
    baseHandler := base.NewBaseHandler(client, interfaces.NamespaceScope, interfaces.CoreAPIGroup)
    // ...
    return &ResourceHandlerImpl{
        handler:     baseHandler,
        baseHandler: baseResourceHandler,
    }
}
```

优势：
- 松耦合设计
- 便于单元测试
- 配置集中管理

## 🔧 功能实现

### 🛠️ 资源操作工具

项目实现了对多个 API 组的完整资源操作：

#### 📦 核心 API 组 (v1)
- Pod、Service、ConfigMap、Secret 等资源的 CRUD 操作
- 额外功能：获取 Pod 日志、描述资源

#### 📦 应用 API 组 (apps/v1)
- Deployment、StatefulSet、DaemonSet、ReplicaSet 的完整支持

#### 📦 其他 API 组
- 批处理 (batch/v1)：Job、CronJob
- 网络 (networking.k8s.io/v1)：Ingress、NetworkPolicy
- RBAC (rbac.authorization.k8s.io/v1)：Role、RoleBinding 等
- 存储 (storage.k8s.io/v1)：StorageClass、VolumeAttachment
- 自动扩缩容 (autoscaling/v1)：HorizontalPodAutoscaler

### 🔧 通用工具

集群管理和运维工具：

```go
// 工具定义常量
const (
    GET_CLUSTER_INFO  = "GET_CLUSTER_INFO"    // 获取集群信息
    GET_API_RESOURCES = "GET_API_RESOURCES"   // 获取API资源列表
    SEARCH_RESOURCES  = "SEARCH_RESOURCES"    // 搜索资源
    EXPLAIN_RESOURCE  = "EXPLAIN_RESOURCE"    // 解释资源结构
    APPLY_MANIFEST    = "APPLY_MANIFEST"      // 应用资源清单
    VALIDATE_MANIFEST = "VALIDATE_MANIFEST"   // 验证资源清单
    DIFF_MANIFEST     = "DIFF_MANIFEST"       // 比较资源清单
    GET_EVENTS        = "GET_EVENTS"          // 获取事件
)
```

## 📝 工具注册机制

处理程序通过 `Register` 方法注册工具：

```go
// 资源处理程序注册示例
func (h *ResourceHandler) Register(server *server.MCPServer) {
    prefix := h.resourcePrefix
    
    // 注册列出资源工具
    server.AddTool(mcp.NewTool(fmt.Sprintf("LIST_%s_RESOURCES", prefix),
        mcp.WithDescription("列出资源"),
        mcp.WithString("kind", mcp.Required()),
        mcp.WithString("apiVersion", mcp.Required()),
        // 更多参数...
    ), h.ListResources)
    
    // 注册其他工具...
}
```

## 🖥️ 服务器实现

项目支持两种服务模式：

1. **标准输入/输出模式 (stdio)**
   ```go
   // 创建服务
   mcpServer := server.NewMCPServer("kubectl-mcp", "1.0.0")
   // 启动服务
   server.ServeStdio(mcpServer)
   ```

2. **服务器发送事件模式 (SSE)**
   ```go
   // 创建服务
   mcpSseServer := server.NewSSEServer(mcpServer)
   // 启动服务
   mcpSseServer.Start(":" + strconv.Itoa(port))
   ```

## 📚 开发指南

### 🔍 添加新 API 组支持

1. 在 `interfaces/interfaces.go` 中添加新的 API 组常量
   ```go
   const (
       // 现有API组...
       NewAPIGroup APIGroup = "new"
   )
   ```

2. 创建新的处理程序实现
   ```go
   package new

   // 创建处理程序
   func NewResourceHandler(client client.KubernetesClient) interfaces.ResourceHandler {
       baseHandler := base.NewBaseHandler(client, interfaces.NamespaceScope, interfaces.NewAPIGroup)
       baseResourceHandler := base.NewResourceHandlerPtr(baseHandler, "NEW")
       return &ResourceHandlerImpl{
           handler:     baseHandler,
           baseHandler: baseResourceHandler,
       }
   }
   ```

3. 在工厂接口和实现中添加创建方法
   ```go
   // 添加到接口
   type HandlerFactory interface {
       // 现有方法...
       CreateNewHandler() ResourceHandler
   }
   
   // 实现方法
   func (f *HandlerFactoryImpl) CreateNewHandler() interfaces.ResourceHandler {
       return new.NewResourceHandler(f.client)
   }
   ```

4. 在 `provider.go` 中注册处理程序
   ```go
   handlers := []interfaces.ToolHandler{
       // 现有处理程序...
       factory.CreateNewHandler(),
   }
   ```

### 🔍 添加新工具

在合适的处理程序中添加工具：

```go
// 1. 定义常量
const (
    // 现有常量...
    MY_NEW_TOOL = "MY_NEW_TOOL"
)

// 2. 实现处理方法
func (h *UtilityHandler) MyNewToolHandler(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
    // 实现逻辑...
    return &mcp.CallToolResult{
        Content: []mcp.Content{
            mcp.TextContent{
                Type: "text",
                Text: "结果内容",
            },
        },
    }, nil
}

// 3. 注册工具
func (h *UtilityHandler) Register(server *server.MCPServer) {
    // 现有注册...
    server.AddTool(mcp.NewTool(MY_NEW_TOOL,
        mcp.WithDescription("新工具描述"),
        // 参数定义...
    ), h.MyNewToolHandler)
}

// 4. 更新分派
func (h *UtilityHandler) Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
    switch request.Method {
    // 现有分派...
    case MY_NEW_TOOL:
        return h.MyNewToolHandler(ctx, request)
    }
}
```

## 🚀 部署说明

### 📋 环境要求

- Go 1.24 或更高版本
- Kubernetes 集群访问（通过 kubeconfig 或服务账户）

### 🔧 构建与运行

```bash
# 本地构建
make build

# 运行服务器（标准输入/输出模式）
./bin/kubernetes-mcp server

# 运行服务器（SSE模式）
./bin/kubernetes-mcp server --transport=sse --port 8080

# 指定kubeconfig
./bin/kubernetes-mcp server --kubeconfig=/path/to/your/kubeconfig
```

### 🐳 Docker 部署

```bash
# 构建映像
docker build -t kubernetes-mcp:latest .

# 运行容器
docker run -p 8080:8080 -v ~/.kube:/root/.kube kubernetes-mcp:latest server --transport=sse
```

### ☸️ Kubernetes 部署

```bash
# 应用部署清单
kubectl apply -f kubernetes-mcp.yaml
```

## ✅ 最佳实践

1. **模块化设计**：将功能拆分为小型、专注的组件
2. **接口抽象**：通过接口定义行为，便于测试和扩展
3. **参数验证**：在处理方法开始处验证输入参数
4. **错误处理**：提供详细的错误信息，记录适当的日志
5. **统一命名**：遵循一致的命名约定，提高代码可读性

## 🔮 未来规划

1. 增加更多资源类型支持
2. 实现高级查询和过滤功能
3. 添加事件监听和实时更新
4. 增强安全认证机制
5. 提供资源关系可视化
6. 集群健康检查和自动诊断