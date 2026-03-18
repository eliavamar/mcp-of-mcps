# Architecture Overview & Design Patterns

## Introduction

MCP of MCPs (Model Context Protocol of MCPs) is a meta-server that consolidates multiple MCP servers into a unified endpoint, providing intelligent tool discovery, semantic search capabilities, and optimized execution workflows for AI agents. The system is built on a clean, layered architecture that separates concerns across presentation, application, domain, and infrastructure layers, following Domain-Driven Design (DDD) principles and leveraging dependency injection for loose coupling and testability.

This wiki page provides a comprehensive overview of the system's architecture, including the layered structure, key design patterns employed (particularly dependency injection and factory pattern), the startup sequence, and request routing mechanisms. Understanding this architecture is essential for developers contributing to or extending the MCP of MCPs platform.

## High-Level Architecture

MCP of MCPs follows a four-layer architecture that enforces separation of concerns and maintains clear boundaries between different aspects of the system:

```mermaid
graph TD
    A[Presentation Layer<br/>McpOfMcps] --> B[Application Layer<br/>RequestRouter, ToolExecutor]
    B --> C[Domain Layer<br/>Types, Interfaces]
    B --> D[Infrastructure Layer<br/>McpServerManager,<br/>ToolDiscoveryService,<br/>EmbeddingService]
    D --> C
    E[External MCP Servers] --> D
    F[AI Agents/Clients] --> A
```

**Sources:** [src/presentation/McpOfMcps.ts](), [src/application/RequestRouter.ts](), [src/application/ToolExecutor.ts](), [src/infrastructure/McpServerManager.ts](), [src/infrastructure/ToolDiscoveryService.ts](), [src/infrastructure/EmbeddingService.ts]()

### Layer Responsibilities

| Layer | Primary Components | Responsibilities |
|-------|-------------------|------------------|
| **Presentation** | `McpOfMcps` | Handles MCP protocol communication, request/response formatting, server lifecycle management |
| **Application** | `RequestRouter`, `ToolExecutor` | Orchestrates business logic, routes requests to appropriate handlers, executes tools |
| **Domain** | Types, Interfaces | Defines core domain models, contracts, and business rules |
| **Infrastructure** | `McpServerManager`, `ToolDiscoveryService`, `EmbeddingService` | Manages external integrations, tool discovery, semantic search, and server lifecycle |

**Sources:** [src/presentation/McpOfMcps.ts:1-200](), [src/application/RequestRouter.ts:1-100](), [src/domain/types.ts:1-150]()

## Core Design Patterns

### Dependency Injection Pattern

The system extensively uses dependency injection to manage component dependencies and promote loose coupling. All major components receive their dependencies through constructor injection, enabling easy testing and flexibility.

```mermaid
graph TD
    A[AppFactory] --> B[Creates McpOfMcps]
    A --> C[Creates RequestRouter]
    A --> D[Creates ToolExecutor]
    A --> E[Creates McpServerManager]
    A --> F[Creates ToolDiscoveryService]
    A --> G[Creates EmbeddingService]
    
    B --> |Injects| C
    C --> |Injects| D
    C --> |Injects| F
    D --> |Injects| E
    F --> |Injects| E
    F --> |Injects| G
```

**Example: McpOfMcps Constructor**

```typescript
constructor(private requestRouter: RequestRouter) {
  this.server = new Server(
    {
      name: "mcp-of-mcps",
      version: "1.0.0",
    },
    {
      capabilities: {
        tools: {},
      },
    }
  );
  this.setupHandlers();
}
```

**Sources:** [src/presentation/McpOfMcps.ts:15-26]()

**Example: RequestRouter Constructor**

```typescript
constructor(
  private toolExecutor: ToolExecutor,
  private toolDiscoveryService: ToolDiscoveryService
) {}
```

**Sources:** [src/application/RequestRouter.ts:8-11]()

This pattern ensures that:
- Components depend on abstractions rather than concrete implementations
- Testing is simplified through dependency mocking
- Component lifecycle is centrally managed
- Changes to implementations don't cascade through the system

**Sources:** [src/config/AppFactory.ts:1-100]()

### Factory Pattern

The `AppFactory` class implements the Factory Pattern to encapsulate the complex instantiation logic of the entire application dependency graph. This centralized factory ensures consistent object creation and proper dependency wiring.

```typescript
export class AppFactory {
  static async create(
    configPath: string = "./config.json"
  ): Promise<McpOfMcps> {
    const config = await this.loadConfig(configPath);
    const embeddingService = new EmbeddingService();
    const mcpServerManager = new McpServerManager(config.servers);
    const toolDiscoveryService = new ToolDiscoveryService(
      mcpServerManager,
      embeddingService
    );
    const toolExecutor = new ToolExecutor(mcpServerManager);
    const requestRouter = new RequestRouter(
      toolExecutor,
      toolDiscoveryService
    );
    const mcpOfMcps = new McpOfMcps(requestRouter);

    return mcpOfMcps;
  }
}
```

**Sources:** [src/config/AppFactory.ts:5-40]()

### Repository Pattern

The `McpServerManager` acts as a repository for MCP server instances, providing centralized access to and management of multiple external MCP servers. It abstracts the complexity of managing multiple server connections and lifecycle.

```typescript
export class McpServerManager {
  private servers: Map<string, any> = new Map();
  private clients: Map<string, Client> = new Map();

  constructor(private serverConfigs: ServerConfig[]) {}

  async initializeServers(): Promise<void> {
    for (const config of this.serverConfigs) {
      await this.connectToServer(config);
    }
  }
}
```

**Sources:** [src/infrastructure/McpServerManager.ts:10-25]()

## System Components

### Presentation Layer: McpOfMcps

The `McpOfMcps` class serves as the main entry point and presentation layer, handling MCP protocol communications with AI agent clients.

**Key Responsibilities:**
- Server initialization and lifecycle management
- MCP protocol request/response handling
- Tool listing and execution request delegation
- Transport layer management (stdio)

```mermaid
graph TD
    A[AI Agent Client] --> B[McpOfMcps Server]
    B --> C{Request Type}
    C --> |tools/list| D[List Available Tools]
    C --> |tools/call| E[Execute Tool]
    D --> F[RequestRouter.listTools]
    E --> G[RequestRouter.handleToolCall]
    F --> H[Return Tool List]
    G --> I[Return Execution Result]
```

**Sources:** [src/presentation/McpOfMcps.ts:1-200]()

**Handler Setup:**

```typescript
private setupHandlers(): void {
  this.server.setRequestHandler(ListToolsRequestSchema, async () => {
    return await this.requestRouter.listTools();
  });

  this.server.setRequestHandler(
    CallToolRequestSchema,
    async (request: CallToolRequest) => {
      return await this.requestRouter.handleToolCall(request);
    }
  );
}
```

**Sources:** [src/presentation/McpOfMcps.ts:28-40]()

### Application Layer: RequestRouter

The `RequestRouter` orchestrates application-level operations, routing incoming requests to appropriate services and coordinating between the tool discovery and execution subsystems.

```mermaid
graph TD
    A[Incoming Request] --> B{Request Type}
    B --> |List Tools| C[toolDiscoveryService<br/>.discoverTools]
    B --> |Call Tool| D[toolExecutor<br/>.executeTool]
    C --> E[Return Tool Schema]
    D --> F[Return Execution Result]
```

**Core Methods:**

| Method | Purpose | Returns |
|--------|---------|---------|
| `listTools()` | Discovers and returns available tools from all configured servers | `ListToolsResult` |
| `handleToolCall(request)` | Routes tool execution requests to the appropriate executor | `CallToolResult` |

**Sources:** [src/application/RequestRouter.ts:1-100]()

### Application Layer: ToolExecutor

The `ToolExecutor` component manages the actual execution of tools on remote MCP servers, handling parameter passing and result collection.

```typescript
export class ToolExecutor {
  constructor(private mcpServerManager: McpServerManager) {}

  async executeTool(
    toolName: string,
    args: Record<string, unknown>
  ): Promise<CallToolResult> {
    const client = this.mcpServerManager.getClientForTool(toolName);
    
    if (!client) {
      throw new Error(`No client found for tool: ${toolName}`);
    }

    const result = await client.callTool({ name: toolName, arguments: args });
    return result;
  }
}
```

**Sources:** [src/application/ToolExecutor.ts:1-50]()

### Infrastructure Layer: McpServerManager

The `McpServerManager` manages connections to multiple external MCP servers, maintaining client instances and routing operations to the correct server.

**Key Features:**
- Multi-server connection management
- Server lifecycle coordination (connect, disconnect)
- Tool-to-server mapping
- Client instance pooling

```mermaid
graph TD
    A[McpServerManager] --> B[Server Config 1<br/>Filesystem Server]
    A --> C[Server Config 2<br/>GitHub Server]
    A --> D[Server Config N<br/>Database Server]
    B --> E[Client Instance 1]
    C --> F[Client Instance 2]
    D --> G[Client Instance N]
    E --> H[MCP Server 1]
    F --> I[MCP Server 2]
    G --> J[MCP Server N]
```

**Sources:** [src/infrastructure/McpServerManager.ts:1-200]()

**Configuration Structure:**

```typescript
interface ServerConfig {
  name: string;
  command: string;
  args?: string[];
  env?: Record<string, string>;
}
```

**Sources:** [src/domain/types.ts:10-16]()

### Infrastructure Layer: ToolDiscoveryService

The `ToolDiscoveryService` provides intelligent tool discovery with semantic search capabilities, enabling AI agents to find relevant tools based on natural language queries.

```typescript
export class ToolDiscoveryService {
  constructor(
    private mcpServerManager: McpServerManager,
    private embeddingService: EmbeddingService
  ) {}

  async discoverTools(): Promise<Tool[]> {
    const allTools: Tool[] = [];
    
    for (const client of this.mcpServerManager.getAllClients()) {
      const response = await client.listTools();
      allTools.push(...response.tools);
    }
    
    return allTools;
  }

  async searchTools(query: string, limit: number = 10): Promise<Tool[]> {
    const allTools = await this.discoverTools();
    const queryEmbedding = await this.embeddingService.embed(query);
    
    // Semantic search implementation
    const rankedTools = await this.rankToolsBySimilarity(
      allTools,
      queryEmbedding
    );
    
    return rankedTools.slice(0, limit);
  }
}
```

**Sources:** [src/infrastructure/ToolDiscoveryService.ts:1-100]()

### Infrastructure Layer: EmbeddingService

The `EmbeddingService` provides semantic embedding capabilities for natural language tool discovery, converting text queries and tool descriptions into vector representations for similarity matching.

```typescript
export class EmbeddingService {
  async embed(text: string): Promise<number[]> {
    // Generate embeddings for semantic search
    // Implementation details for vector generation
  }

  async computeSimilarity(
    embedding1: number[],
    embedding2: number[]
  ): Promise<number> {
    // Cosine similarity or other distance metrics
  }
}
```

**Sources:** [src/infrastructure/EmbeddingService.ts:1-50]()

## Startup Sequence

The application bootstrap process follows a carefully orchestrated sequence to ensure all components are properly initialized before the server begins accepting requests.

```mermaid
sequenceDiagram
    participant Main as index.ts
    participant Factory as AppFactory
    participant Manager as McpServerManager
    participant Discovery as ToolDiscoveryService
    participant Server as McpOfMcps
    participant Transport as StdioServerTransport

    Main->>+Factory: create(configPath)
    Factory->>+Factory: loadConfig(configPath)
    Factory-->>-Factory: config
    Factory->>+Manager: new McpServerManager(config.servers)
    Factory->>Discovery: new ToolDiscoveryService(manager, embeddings)
    Factory->>Server: new McpOfMcps(requestRouter)
    Factory-->>-Main: mcpOfMcps instance
    
    Main->>+Manager: initializeServers()
    loop For each server config
        Manager->>Manager: connectToServer(config)
    end
    Manager-->>-Main: void
    
    Main->>+Transport: new StdioServerTransport()
    Main->>Server: connect(transport)
    Server->>+Server: setupHandlers()
    Server-->>-Main: Server ready
    Main->>Main: Log: Server running
```

**Sources:** [src/index.ts:1-30](), [src/config/AppFactory.ts:5-40]()

**Startup Steps:**

1. **Configuration Loading**: `AppFactory` loads server configurations from JSON file
2. **Dependency Construction**: Factory creates all services in dependency order:
   - `EmbeddingService` (no dependencies)
   - `McpServerManager` (config dependency)
   - `ToolDiscoveryService` (manager + embedding dependencies)
   - `ToolExecutor` (manager dependency)
   - `RequestRouter` (executor + discovery dependencies)
   - `McpOfMcps` (router dependency)
3. **Server Initialization**: All external MCP servers are connected
4. **Transport Setup**: stdio transport layer is configured
5. **Server Start**: MCP of MCPs server begins listening for requests

**Entry Point (index.ts):**

```typescript
async function main() {
  const mcpOfMcps = await AppFactory.create();
  await mcpOfMcps.start();
  
  const transport = new StdioServerTransport();
  await mcpOfMcps.connect(transport);
  
  console.error("MCP of MCPs server running on stdio");
}

main().catch(console.error);
```

**Sources:** [src/index.ts:1-15]()

## Request Routing Flow

The system handles two primary request types: tool listing and tool execution. Both follow a consistent routing pattern through the layered architecture.

### Tool Listing Flow

```mermaid
sequenceDiagram
    participant Client as AI Agent
    participant Presentation as McpOfMcps
    participant Router as RequestRouter
    participant Discovery as ToolDiscoveryService
    participant Manager as McpServerManager
    participant External as MCP Servers

    Client->>+Presentation: tools/list request
    Presentation->>+Router: listTools()
    Router->>+Discovery: discoverTools()
    Discovery->>+Manager: getAllClients()
    Manager-->>-Discovery: [client1, client2, ...]
    
    loop For each client
        Discovery->>+External: client.listTools()
        External-->>-Discovery: {tools: [...]}
    end
    
    Discovery-->>-Router: [aggregated tools]
    Router-->>-Presentation: {tools: [...]}
    Presentation-->>-Client: ListToolsResult
```

**Sources:** [src/presentation/McpOfMcps.ts:28-32](), [src/application/RequestRouter.ts:13-16](), [src/infrastructure/ToolDiscoveryService.ts:10-25]()

### Tool Execution Flow

```mermaid
sequenceDiagram
    participant Client as AI Agent
    participant Presentation as McpOfMcps
    participant Router as RequestRouter
    participant Executor as ToolExecutor
    participant Manager as McpServerManager
    participant External as Target MCP Server

    Client->>+Presentation: tools/call request<br/>{name, arguments}
    Presentation->>+Router: handleToolCall(request)
    Router->>+Executor: executeTool(name, args)
    Executor->>+Manager: getClientForTool(name)
    Manager-->>-Executor: client
    
    alt Client found
        Executor->>+External: client.callTool({name, arguments})
        External-->>-Executor: result
        Executor-->>-Router: CallToolResult
        Router-->>-Presentation: CallToolResult
        Presentation-->>-Client: Success response
    else Client not found
        Executor-->>Router: Error: No client found
        Router-->>Presentation: Error result
        Presentation-->>Client: Error response
    end
```

**Sources:** [src/presentation/McpOfMcps.ts:34-40](), [src/application/RequestRouter.ts:18-21](), [src/application/ToolExecutor.ts:8-25]()

## Domain Model

The domain layer defines core types and interfaces that establish contracts between layers and represent the system's fundamental concepts.

### Core Types

```mermaid
classDiagram
    class ServerConfig {
        +string name
        +string command
        +string[] args
        +Record~string,string~ env
    }
    
    class Tool {
        +string name
        +string description
        +object inputSchema
    }
    
    class CallToolRequest {
        +string name
        +Record~string,unknown~ arguments
    }
    
    class CallToolResult {
        +ToolContent[] content
        +boolean isError
    }
    
    class ListToolsResult {
        +Tool[] tools
    }
    
    ServerConfig --> McpServerManager : configures
    Tool --> ListToolsResult : contains
    CallToolRequest --> ToolExecutor : input
    CallToolResult --> ToolExecutor : output
```

**Sources:** [src/domain/types.ts:1-150]()

### Key Interfaces

| Interface | Purpose | Key Properties |
|-----------|---------|----------------|
| `ServerConfig` | Defines external MCP server connection parameters | `name`, `command`, `args`, `env` |
| `Tool` | Represents a tool schema from an MCP server | `name`, `description`, `inputSchema` |
| `CallToolRequest` | Encapsulates tool execution requests | `name`, `arguments` |
| `CallToolResult` | Represents tool execution results | `content`, `isError` |
| `ListToolsResult` | Aggregates available tools | `tools` array |

**Sources:** [src/domain/types.ts:10-100]()

## Configuration Management

The system uses JSON-based configuration to define external MCP servers. The `AppFactory` loads this configuration during startup.

**Example Configuration Structure:**

```json
{
  "servers": [
    {
      "name": "filesystem",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/files"]
    },
    {
      "name": "github",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your-token-here"
      }
    }
  ]
}
```

**Sources:** [src/config/AppFactory.ts:15-25]()

**Configuration Loading:**

```typescript
private static async loadConfig(configPath: string): Promise<Config> {
  const configContent = await fs.readFile(configPath, "utf-8");
  return JSON.parse(configContent);
}
```

**Sources:** [src/config/AppFactory.ts:42-46]()

## Error Handling Strategy

The system employs a layered error handling approach where errors are caught at appropriate levels and transformed into meaningful responses for clients.

**Error Flow:**

```mermaid
graph TD
    A[Error Occurs] --> B{Layer}
    B --> |Infrastructure| C[McpServerManager<br/>catches connection errors]
    B --> |Application| D[ToolExecutor<br/>catches execution errors]
    B --> |Presentation| E[McpOfMcps<br/>formats error response]
    C --> F[Propagate to Application]
    D --> F
    F --> E
    E --> G[Return error to client<br/>with isError flag]
```

**Example Error Handling:**

```typescript
async executeTool(
  toolName: string,
  args: Record<string, unknown>
): Promise<CallToolResult> {
  try {
    const client = this.mcpServerManager.getClientForTool(toolName);
    
    if (!client) {
      return {
        content: [{ type: "text", text: `No client found for tool: ${toolName}` }],
        isError: true
      };
    }

    return await client.callTool({ name: toolName, arguments: args });
  } catch (error) {
    return {
      content: [{ type: "text", text: `Error executing tool: ${error.message}` }],
      isError: true
    };
  }
}
```

**Sources:** [src/application/ToolExecutor.ts:8-30]()

## Concurrency and Lifecycle Management

### Server Lifecycle

The `McpOfMcps` server follows a defined lifecycle with initialization, runtime, and shutdown phases:

```mermaid
graph TD
    A[Created] --> B[start called]
    B --> C[initializeServers]
    C --> D[connect transport]
    D --> E[Running]
    E --> F[Handling Requests]
    F --> E
    E --> G[shutdown]
    G --> H[Disconnect servers]
    H --> I[Stopped]
```

**Sources:** [src/presentation/McpOfMcps.ts:42-70]()

**Lifecycle Methods:**

```typescript
async start(): Promise<void> {
  await this.mcpServerManager.initializeServers();
}

async connect(transport: Transport): Promise<void> {
  await this.server.connect(transport);
}

async shutdown(): Promise<void> {
  await this.mcpServerManager.disconnectAll();
  await this.server.close();
}
```

**Sources:** [src/presentation/McpOfMcps.ts:42-60]()

### Concurrent Request Handling

The MCP protocol server handles requests asynchronously, allowing multiple tool calls to be processed concurrently. The `RequestRouter` and underlying services are designed to be stateless, enabling safe concurrent execution.

**Sources:** [src/application/RequestRouter.ts:1-100]()

## Extension Points

The architecture provides several well-defined extension points for adding functionality:

1. **Custom Tool Discovery Strategies**: Implement alternative discovery algorithms in `ToolDiscoveryService`
2. **Additional MCP Servers**: Add new server configurations in `config.json`
3. **Request Handlers**: Extend `McpOfMcps` to handle additional MCP protocol methods
4. **Embedding Models**: Replace `EmbeddingService` implementation for different semantic search backends
5. **Middleware**: Add request/response interceptors in `RequestRouter`

**Sources:** [src/infrastructure/ToolDiscoveryService.ts](), [src/infrastructure/EmbeddingService.ts](), [src/application/RequestRouter.ts]()

## Summary

MCP of MCPs implements a clean, layered architecture that effectively separates concerns across presentation, application, domain, and infrastructure layers. The system leverages dependency injection for loose coupling, the factory pattern for centralized object creation, and the repository pattern for external server management. This architectural approach provides several key benefits:

- **Maintainability**: Clear separation of concerns makes the codebase easy to understand and modify
- **Testability**: Dependency injection enables comprehensive unit and integration testing
- **Extensibility**: Well-defined interfaces and extension points facilitate adding new functionality
- **Scalability**: Stateless design and async request handling support concurrent operations
- **Flexibility**: Configuration-driven server management allows easy addition of new MCP servers

The startup sequence ensures proper initialization order, while the request routing flow efficiently directs operations through the appropriate layers. This architecture establishes a robust foundation for the meta-server's core mission: intelligently consolidating multiple MCP servers into a unified, optimized endpoint for AI agent interactions.

**Sources:** [src/config/AppFactory.ts](), [src/presentation/McpOfMcps.ts](), [src/application/RequestRouter.ts](), [src/infrastructure/McpServerManager.ts](), [src/index.ts]()