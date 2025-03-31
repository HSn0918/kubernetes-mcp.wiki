# Kubernetes-MCP 项目开发文档

## 项目概述

Kubernetes-MCP 是一个基于 Model Capable Protocol (MCP) 的 Kubernetes 集群管理工具，提供与 Kubernetes 集群交互的一系列功能。该项目采用 Go 语言开发，通过实现 MCP 协议，允许大语言模型等 AI 客户端直接执行 Kubernetes 相关操作。

## 架构设计

### 系统架构

项目采用模块化设计，主要组件包括：
- MCP 服务器：实现 Model Capable Protocol，处理客户端请求
- 资源处理程序：实现与不同 Kubernetes 资源交互的功能
- 客户端适配器：封装 Kubernetes 客户端操作
- 工具注册：将各种操作能力注册为 MCP 工具

### 核心模块

1. **MCP 服务器**
   - 实现 MCP 协议的请求-响应处理
   - 支持多种传输方式（stdio、sse）
   - 注册和调用工具方法

2. **处理程序框架**
   - 工厂模式：统一创建和管理各种处理程序
   - 接口抽象：定义统一的处理程序接口
   - 组合复用：基础功能与特定 API 组处理逻辑分离
   
3. **资源操作**
   - 标准 CRUD 操作：覆盖所有 Kubernetes 资源的基本操作
   - 过滤功能：支持标签选择器进行资源筛选
   - 额外工具：如获取日志、描述资源等扩展功能

4. **通用工具**
   - 集群管理：获取集群信息、资源清单
   - 清单操作：验证、应用和比较资源清单
   - 资源搜索：跨命名空间和资源类型搜索

## 代码组织

### 目录结构

```
kubernetes-mcp/
├── cmd/                 # 命令行入口
├── pkg/                 # 业务逻辑包
│   ├── client/          # Kubernetes 客户端封装
│   ├── handlers/        # MCP 工具处理程序
│   │   ├── apis/        # 各 API 组特定实现
│   │   │   ├── apps/    # Apps API 组处理
│   │   │   ├── batch/   # Batch API 组处理
│   │   │   └── ...      # 其他 API 组
│   │   ├── base/        # 基础处理程序实现
│   │   └── interfaces/  # 接口定义
│   └── logger/          # 日志工具
└── internal/            # 内部实现
```

### 关键接口

项目定义了多种接口以实现功能分离和扩展：

1. **ToolHandler**：所有处理程序的基础接口
   ```go
   type ToolHandler interface {
       Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
       Register(server *server.MCPServer)
       GetScope() ResourceScope
       GetAPIGroup() APIGroup
   }
   ```

2. **ResourceHandler**：资源操作处理程序接口
   ```go
   type ResourceHandler interface {
       ToolHandler
       ListResources(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
       GetResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
       DescribeResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
       CreateResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
       UpdateResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
       DeleteResource(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)
   }
   ```

3. **HandlerFactory**：处理程序工厂接口
   ```go
   type HandlerFactory interface {
       CreateCoreHandler() ResourceHandler
       CreateAppsHandler() ResourceHandler
       // ... 其他 API 组处理程序创建方法
       CreateUtilityHandler() ToolHandler
   }
   ```

## 设计模式

### 工厂模式

项目广泛使用工厂模式创建各种处理程序，如 `HandlerFactory`。这提供了以下优势：
- 统一的创建接口
- 隐藏具体实现细节
- 便于扩展新的处理程序类型
- 简化测试（通过模拟工厂）

```go
// 工厂接口
type HandlerFactory interface {
    CreateCoreHandler() ResourceHandler
    // ... 其他方法
}

// 工厂实现
type HandlerFactoryImpl struct {
    client client.KubernetesClient
}

// 工厂方法
func (f *HandlerFactoryImpl) CreateCoreHandler() interfaces.ResourceHandler {
    return corev1.NewResourceHandler(f.client)
}
```

### 组合模式

项目通过组合而非继承实现功能复用：

```go
// 资源处理程序实现
type ResourceHandlerImpl struct {
    handler     base.Handler
    baseHandler interfaces.BaseResourceHandler
}

// 通过组合复用基础处理程序功能
func (h *ResourceHandlerImpl) GetResource(...) (...) {
    return h.baseHandler.GetResource(...)
}
```

### 依赖注入

项目使用依赖注入模式传递客户端和配置：

```go
// 创建处理程序时注入客户端
func NewResourceHandler(client client.KubernetesClient) interfaces.ResourceHandler {
    baseHandler := base.NewBaseHandler(client, interfaces.NamespaceScope, interfaces.CoreAPIGroup)
    // ...
}
```

## 工具实现

### 资源操作工具

项目为各个 API 组实现了完整的资源操作功能：

1. **资源列表**：支持命名空间和标签过滤
   ```go
   // 示例使用
   LIST_CORE_RESOURCES kind=Pod apiVersion=v1 namespace=default labelSelector=app=nginx
   ```

2. **资源获取**：以 YAML 格式检索资源
   ```go
   GET_CORE_RESOURCE kind=Pod apiVersion=v1 name=nginx-pod namespace=default
   ```

3. **资源创建/更新**：从 YAML 清单创建或更新资源
   ```go
   CREATE_CORE_RESOURCE yaml="apiVersion: v1\nkind: Pod\n..."
   ```

### 通用工具

项目实现了一系列通用工具，用于集群管理和故障排查：

```go
// 工具定义
const (
    GET_CLUSTER_INFO    = "GET_CLUSTER_INFO"
    GET_API_RESOURCES   = "GET_API_RESOURCES"
    SEARCH_RESOURCES    = "SEARCH_RESOURCES"
    EXPLAIN_RESOURCE    = "EXPLAIN_RESOURCE"
    // ...其他工具
)

// 注册示例
server.AddTool(mcp.NewTool(GET_CLUSTER_INFO,
    mcp.WithDescription("Get Kubernetes cluster information"),
), h.GetClusterInfo)
```

## 开发指南

### 添加新功能

1. **添加新的工具处理程序**

   如果要添加通用功能，最好在 `pkg/handlers/base/utility_handler.go` 中添加：

   ```go
   // 1. 定义工具常量
   const (
       // 现有常量
       MY_NEW_TOOL = "MY_NEW_TOOL"
   )

   // 2. 注册工具
   func (h *UtilityHandler) Register(server *server.MCPServer) {
       // 已有注册...
       
       // 新工具注册
       server.AddTool(mcp.NewTool(MY_NEW_TOOL,
           mcp.WithDescription("My new tool description"),
           mcp.WithString("param1", 
               mcp.Description("Parameter description"),
               mcp.Required(),
           ),
       ), h.MyNewToolHandler)
   }

   // 3. 添加处理方法
   func (h *UtilityHandler) MyNewToolHandler(
       ctx context.Context,
       request mcp.CallToolRequest,
   ) (*mcp.CallToolResult, error) {
       // 处理逻辑...
       return &mcp.CallToolResult{
           Content: []mcp.Content{
               mcp.TextContent{
                   Type: "text",
                   Text: "结果内容",
               },
           },
       }, nil
   }

   // 4. 在 Handle 方法中添加分派
   func (h *UtilityHandler) Handle(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
       switch request.Method {
       // 已有分派...
       case MY_NEW_TOOL:
           return h.MyNewToolHandler(ctx, request)
       // ...
       }
   }
   ```

2. **添加新的资源类型支持**

   如需支持新的 API 组或资源类型，需要：
   - 在 `interfaces/interfaces.go` 中添加新的 API 组常量
   - 创建新的处理程序包和实现类
   - 在工厂接口和实现中添加创建方法
   - 在 `provider.go` 中注册新的处理程序

### 最佳实践

1. **工厂方法注册**：始终通过工厂方法创建处理程序，保持一致性
2. **参数验证**：在处理方法开始处验证输入参数
3. **错误处理**：提供详细的错误信息，并记录适当的日志
4. **接口抽象**：通过接口定义功能，便于扩展和测试

## 部署指南

### 环境要求
- Go 1.24+
- Kubernetes 集群（任何支持的版本）
- 有效的 kubeconfig 文件

### 构建与运行

```bash
# 构建
go build -o kubernetes-mcp ./cmd/kubernetes-mcp

# 运行（标准 I/O 模式）
./kubernetes-mcp server

# 运行（SSE 模式）
./kubernetes-mcp server --transport=sse --port 8080

# 指定 kubeconfig
./kubernetes-mcp server --kubeconfig=/path/to/your/kubeconfig
```

### Docker 部署

```bash
# 构建镜像
docker build -t kubernetes-mcp:latest .

# 运行容器
docker run -p 8080:8080 -v ~/.kube:/root/.kube kubernetes-mcp:latest server --transport=sse
```

## 未来计划

1. 实现通用工具的完整功能（当前仅有框架）
2. 添加新的特定资源类型功能
3. 支持更多高级过滤和查询选项
4. 增强错误处理和诊断能力
5. 添加集群健康检查和监控功能
