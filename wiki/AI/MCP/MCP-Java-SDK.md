---
title: MCP Java SDK
created: 2026-04-20
tags: [AI, MCP, Java, SDK, Agent]
---

# MCP Java SDK

## 核心概念

Model Context Protocol (MCP) 是 AI 应用与工具、数据源、资源集成的开源标准。Java SDK (0.15.0) 让 Java 开发者可以构建 MCP Server 和 Client。

## 关键要点

- **三方架构**：Host 管理 Client，Client 从 Server 获取上下文
- **服务端能力**：tools、resources、prompts
- **客户端能力**：sampling、elicitation、logging
- **传输方式**：stdio（标准输入输出）
- **JSON 处理**：使用 JacksonMcpJsonMapper

## 架构

```
MCP Host
  └── MCP Client → MCP Server
                        ├── tools (工具)
                        ├── resources (资源)
                        └── prompts (提示模板)
```

## Maven 依赖

```xml
<dependency>
    <groupId>io.modelcontextprotocol.sdk</groupId>
    <artifactId>mcp</artifactId>
    <version>0.15.0</version>
</dependency>
```

## 服务端示例

```java
public static McpSyncServer createServer() {
    JacksonMcpJsonMapper jsonMapper = new JacksonMcpJsonMapper(new ObjectMapper());
    StdioServerTransportProvider transportProvider = new StdioServerTransportProvider(jsonMapper);

    return McpServer.sync(transportProvider)
      .serverInfo("demo-server", "0.1.0")
      .capabilities(McpSchema.ServerCapabilities.builder()
        .tools(true)
        .logging()
        .build())
      .tools(LoggingTool.logPromptTool())
      .build();
}
```

## 客户端示例

```java
public static McpSyncClient getClient() {
    ServerParameters params = ServerParameters.builder("npx")
      .args("-y", "@modelcontextprotocol/server-everything")
      .build();

    JacksonMcpJsonMapper jsonMapper = new JacksonMcpJsonMapper(new ObjectMapper());
    McpClientTransport transport = new StdioClientTransport(params, jsonMapper);

    return McpClient.sync(transport).build();
}
```

## 应用场景

- 构建 AI Agent 工具服务器
- 企业知识库 MCP 适配器
- 私有数据源桥接

## 来源

- [MCP Java SDK 指南](sources/articles/mcp-java-sdk-guide.md)

## 相关页面

- [[AI/LLM]] - LLM 基础知识
- [[编程/微服务]] - 微服务架构
