# MCP Java SDK 指南

> 来源：https://www.cnblogs.com/didispace/p/19361623
> 作者：程序猿DD
> 发布日期：2025-12-17

## 核心概念

Model Context Protocol (MCP) 是一个开源标准，用于定义 AI 应用与工具、数据源及资源之间的集成方式。MCP Java SDK 为 Java 开发者提供了与 AI 应用连接的库。

## 关键要点

- **三方架构**：MCP Host → MCP Client → MCP Server
- **服务端原语**：tools（工具）、resources（资源）、prompts（提示模版）
- **客户端原语**：sampling（采样）、elicitation（信息补充）、logging（日志）
- **通信两层**：数据层和传输层
- **SDK 版本**：0.15.0

## 架构组件

### MCP Host
管理多个 MCP Client

### MCP Client
从 MCP Server 获取上下文

### MCP Server
向 Client 提供上下文和可调用能力

### 通信层
- **数据层**：定义原语格式
- **传输层**：支持 stdio 等方式

## Maven 依赖

```xml
<dependency>
    <groupId>io.modelcontextprotocol.sdk</groupId>
    <artifactId>mcp</artifactId>
    <version>0.15.0</version>
</dependency>
```

## 服务端代码示例

```java
public static McpSyncServer createServer() {
    JacksonMcpJsonMapper jsonMapper = new JacksonMcpJsonMapper(new ObjectMapper());
    StdioServerTransportProvider transportProvider = new StdioServerTransportProvider(jsonMapper);

    return McpServer.sync(transportProvider)
      .serverInfo("baeldung-demo-server", "0.1.0")
      .capabilities(McpSchema.ServerCapabilities.builder()
        .tools(true)
        .logging()
        .build())
      .tools(LoggingTool.logPromptTool())
      .build();
}
```

## 客户端代码示例

```java
public static McpSyncClient getClient() {
    ServerParameters params = ServerParameters
      .builder("npx")
      .args("-y", "@modelcontextprotocol/server-everything")
      .build();

    JacksonMcpJsonMapper jsonMapper = new JacksonMcpJsonMapper(new ObjectMapper());
    McpClientTransport transport = new StdioClientTransport(params, jsonMapper);

    return McpClient.sync(transport).build();
}
```

## 实践应用

可用于构建：
- AI Agent 工具服务器
- 企业知识库 MCP 适配器
- 私有数据源 MCP 桥接

## 相关页面

- [[AI/LLM]] - LLM 基础知识
- [[编程/微服务]] - 微服务架构
