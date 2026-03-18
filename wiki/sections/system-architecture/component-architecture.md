# Component Architecture

The MCP of MCPs system follows a clean, layered architecture that separates concerns across presentation, application, domain, and infrastructure layers. The architecture is designed to merge multiple Model Context Protocol (MCP) servers into a single unified endpoint, providing semantic tool discovery, selective schema loading, and efficient tool execution capabilities.

This document provides a detailed breakdown of the major components within the system, their responsibilities, key methods, interactions, and the interfaces that define their contracts. The architecture enables AI agents to seamlessly interact with multiple MCP servers through a unified interface while maintaining flexibility and extensibility.

## Architectural Layers

The system is organized into four distinct layers, each with specific responsibilities:

```mermaid
graph TD
    A[Presentation Layer] --> B[Application Layer]
    B --> C[Domain Layer]
    B --> D[Infrastructure Layer]
    D --> C
    
    A1[McpOfMcps] -.-> A
    B1[ToolCallHandler] -.-> B
    B2[ServerRegistryService] -.-> B
    B3[ToolsParserService] -.-> B
    C1[Interfaces] -.-> C
    C2[Models] -.-> C
    D1[McpClient] -.-> D
```

- **Presentation Layer**: Entry point for MCP protocol communication, handling client requests and responses
- **Application Layer**: Business logic orchestration, tool execution, and service coordination
- **Domain Layer**: Core business entities, interfaces, and domain models
- **Infrastructure Layer**: External integrations and MCP server communication

Sources: [src/presentation/McpOfMcps.ts](), [src/application/handlers/ToolCallHandler.ts](), [src/application/services/ServerRegistryService.ts](), [src/application/services/ToolsParserService.ts](), [src/infrastructure/mcp/McpClient.ts]()

## Core Components Overview

| Component | Layer | Primary Responsibility |
|-----------|-------|------------------------|
| McpOfMcps | Presentation | MCP protocol server implementation and request routing |
| ToolCallHandler | Application | Tool execution orchestration and result handling |
| ServerRegistryService | Application | MCP server lifecycle management and discovery |
| ToolsParserService | Application | Tool schema parsing and metadata extraction |
| McpClient | Infrastructure | Low-level MCP server communication |

## Presentation Layer

### McpOfMcps

The `McpOfMcps` class serves as the presentation layer entry point, implementing the MCP (Model Context Protocol) server interface using the `@modelcontextprotocol/sdk`. It acts as the facade that exposes the unified meta-server capabilities to AI agents.

Sources: [src/presentation/McpOfMcps.ts:1-200]()

#### Key Responsibilities

1. **MCP Server Implementation**: Registers and handles MCP protocol methods (`tools/list`, `tools/call`)
2. **Request Routing**: Delegates tool listing and execution to application services
3. **Server Lifecycle Management**: Initializes and connects to registered MCP servers
4. **Error Handling**: Translates application errors to MCP protocol responses

Sources: [src/presentation/McpOfMcps.ts:20-45]()

#### Class Structure

```mermaid
classDiagram
    class McpOfMcps {
        -Server server
        -StdioServerTransport transport
        -IServerRegistry serverRegistry
        -IToolsParser toolsParser
        -IToolCallHandler toolCallHandler
        +constructor(config)
        +start() Promise~void~
        -setupHandlers() void
        -handleToolsList() Promise~Tool[]~
        -handleToolCall(params) Promise~ToolCallResult~
    }
    
    class IServerRegistry {
        <<interface>>
        +registerServer(config) void
        +getAllServers() ServerConfig[]
        +connectAll() Promise~void~
    }
    
    class IToolsParser {
        <<interface>>
        +parseTools(servers) Promise~Tool[]~
    }
    
    class IToolCallHandler {
        <<interface>>
        +handleCall(name, args) Promise~ToolCallResult~
    }
    
    McpOfMcps --> IServerRegistry
    McpOfMcps --> IToolsParser
    McpOfMcps --> IToolCallHandler
```

Sources: [src/presentation/McpOfMcps.ts:10-80](), [src/domain/interfaces/IServerRegistry.ts](), [src/domain/interfaces/IToolsParser.ts](), [src/domain/interfaces/IToolCallHandler.ts]()

#### Key Methods

**Constructor**
```typescript
constructor(config: {
  serverRegistry: IServerRegistry;
  toolsParser: IToolsParser;
  toolCallHandler: IToolCallHandler;
})
```

Initializes the MCP server with dependency-injected services, creating the server instance and transport layer.

Sources: [src/presentation/McpOfMcps.ts:15-25]()

**start(): Promise<void>**

Initiates the meta-server lifecycle:
1. Sets up MCP protocol handlers
2. Connects to all registered MCP servers
3. Starts the stdio transport for client communication

Sources: [src/presentation/McpOfMcps.ts:30-40]()

**handleToolsList(): Promise<Tool[]>**

Handles the `tools/list` MCP method by delegating to `IToolsParser` to aggregate and return all available tools from registered servers.

Sources: [src/presentation/McpOfMcps.ts:50-60]()

**handleToolCall(params): Promise<ToolCallResult>**

Handles the `tools/call` MCP method by:
1. Extracting tool name and arguments from the request
2. Delegating to `IToolCallHandler` for execution
3. Returning the formatted result to the client

Sources: [src/presentation/McpOfMcps.ts:65-80]()

## Application Layer

### ToolCallHandler

The `ToolCallHandler` is the core orchestrator for tool execution, responsible for routing tool calls to the appropriate MCP server and handling the execution lifecycle.

Sources: [src/application/handlers/ToolCallHandler.ts:1-150]()

#### Key Responsibilities

1. **Tool Routing**: Identifies which MCP server owns a requested tool
2. **Execution Delegation**: Invokes tools on the appropriate server
3. **Result Processing**: Formats and returns execution results
4. **Error Handling**: Catches and transforms execution errors

Sources: [src/application/handlers/ToolCallHandler.ts:10-30]()

#### Class Structure

```mermaid
classDiagram
    class ToolCallHandler {
        -IServerRegistry serverRegistry
        +constructor(serverRegistry)
        +handleCall(toolName, args) Promise~ToolCallResult~
        -findServerForTool(toolName) ServerConfig
        -executeToolOnServer(server, toolName, args) Promise~any~
    }
    
    class IToolCallHandler {
        <<interface>>
        +handleCall(toolName, args) Promise~ToolCallResult~
    }
    
    class IServerRegistry {
        <<interface>>
        +getAllServers() ServerConfig[]
        +getServerByName(name) ServerConfig
    }
    
    ToolCallHandler ..|> IToolCallHandler
    ToolCallHandler --> IServerRegistry
```

Sources: [src/application/handlers/ToolCallHandler.ts:15-40](), [src/domain/interfaces/IToolCallHandler.ts:1-15](), [src/domain/interfaces/IServerRegistry.ts:1-25]()

#### Key Methods

**handleCall(toolName: string, args: any): Promise<ToolCallResult>**

Main entry point for tool execution:
1. Validates tool name and arguments
2. Finds the server that provides the tool
3. Executes the tool on the identified server
4. Returns formatted results or error information

Sources: [src/application/handlers/ToolCallHandler.ts:45-70]()

**findServerForTool(toolName: string): ServerConfig | null**

Searches through all registered servers to locate which one provides the requested tool. Returns `null` if no server provides the tool.

Sources: [src/application/handlers/ToolCallHandler.ts:75-95]()

**executeToolOnServer(server: ServerConfig, toolName: string, args: any): Promise<any>**

Invokes the tool on the specified server's MCP client, handling connection state and execution errors.

Sources: [src/application/handlers/ToolCallHandler.ts:100-120]()

#### Tool Call Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant McpOfMcps
    participant ToolCallHandler
    participant ServerRegistry
    participant McpClient
    participant ExternalMCP as External MCP Server

    Client->>+McpOfMcps: tools/call request
    McpOfMcps->>+ToolCallHandler: handleCall(toolName, args)
    ToolCallHandler->>+ServerRegistry: getAllServers()
    ServerRegistry-->>-ToolCallHandler: ServerConfig[]
    
    ToolCallHandler->>ToolCallHandler: findServerForTool(toolName)
    
    alt Tool found
        ToolCallHandler->>+McpClient: callTool(toolName, args)
        McpClient->>+ExternalMCP: MCP tools/call
        ExternalMCP-->>-McpClient: Result
        McpClient-->>-ToolCallHandler: Result
        ToolCallHandler-->>-McpOfMcps: ToolCallResult
        McpOfMcps-->>-Client: Success response
    else Tool not found
        ToolCallHandler-->>McpOfMcps: Error: Tool not found
        McpOfMcps-->>Client: Error response
    end
```

Sources: [src/application/handlers/ToolCallHandler.ts:45-120](), [src/presentation/McpOfMcps.ts:65-80](), [src/infrastructure/mcp/McpClient.ts:80-100]()

### ServerRegistryService

The `ServerRegistryService` manages the lifecycle and metadata of all registered MCP servers, acting as the central registry for server discovery and connection management.

Sources: [src/application/services/ServerRegistryService.ts:1-180]()

#### Key Responsibilities

1. **Server Registration**: Accepts and stores MCP server configurations
2. **Connection Management**: Establishes and maintains connections to all servers
3. **Server Discovery**: Provides lookup capabilities for server metadata
4. **Lifecycle Management**: Handles server initialization and cleanup

Sources: [src/application/services/ServerRegistryService.ts:10-35]()

#### Class Structure

```mermaid
classDiagram
    class ServerRegistryService {
        -Map~string, ServerConfig~ servers
        -Map~string, McpClient~ clients
        +registerServer(config) void
        +getAllServers() ServerConfig[]
        +getServerByName(name) ServerConfig
        +connectAll() Promise~void~
        +disconnect() Promise~void~
        -createClient(config) McpClient
    }
    
    class IServerRegistry {
        <<interface>>
        +registerServer(config) void
        +getAllServers() ServerConfig[]
        +getServerByName(name) ServerConfig
        +connectAll() Promise~void~
    }
    
    class ServerConfig {
        +name string
        +command string
        +args string[]
        +env object
    }
    
    class McpClient {
        +connect() Promise~void~
        +listTools() Promise~Tool[]~
        +callTool(name, args) Promise~any~
    }
    
    ServerRegistryService ..|> IServerRegistry
    ServerRegistryService --> ServerConfig
    ServerRegistryService --> McpClient
```

Sources: [src/application/services/ServerRegistryService.ts:15-60](), [src/domain/interfaces/IServerRegistry.ts:1-25](), [src/domain/models/ServerConfig.ts:1-20](), [src/infrastructure/mcp/McpClient.ts:1-30]()

#### Key Methods

**registerServer(config: ServerConfig): void**

Registers a new MCP server configuration in the registry. Validates that the server name is unique and stores the configuration for later connection.

Sources: [src/application/services/ServerRegistryService.ts:40-55]()

**getAllServers(): ServerConfig[]**

Returns an array of all registered server configurations, used by other components to discover available servers.

Sources: [src/application/services/ServerRegistryService.ts:60-65]()

**getServerByName(name: string): ServerConfig | undefined**

Retrieves a specific server configuration by name, returning `undefined` if not found.

Sources: [src/application/services/ServerRegistryService.ts:70-75]()

**connectAll(): Promise<void>**

Establishes connections to all registered MCP servers concurrently:
1. Creates `McpClient` instances for each server
2. Initiates parallel connection attempts
3. Stores connected clients for future tool calls
4. Handles connection failures gracefully

Sources: [src/application/services/ServerRegistryService.ts:80-110]()

**disconnect(): Promise<void>**

Gracefully shuts down all active MCP client connections and cleans up resources.

Sources: [src/application/services/ServerRegistryService.ts:115-130]()

#### Server Registration and Connection Flow

```mermaid
sequenceDiagram
    participant Config as Configuration
    participant Registry as ServerRegistryService
    participant Client1 as McpClient 1
    participant Client2 as McpClient 2
    participant Server1 as MCP Server 1
    participant Server2 as MCP Server 2

    Config->>+Registry: registerServer(config1)
    Registry->>Registry: Store config1
    Registry-->>-Config: void
    
    Config->>+Registry: registerServer(config2)
    Registry->>Registry: Store config2
    Registry-->>-Config: void
    
    Note over Registry: Application startup
    
    Registry->>+Registry: connectAll()
    
    par Connect to Server 1
        Registry->>+Client1: new McpClient(config1)
        Client1->>+Server1: establish connection
        Server1-->>-Client1: connected
        Client1-->>-Registry: ready
    and Connect to Server 2
        Registry->>+Client2: new McpClient(config2)
        Client2->>+Server2: establish connection
        Server2-->>-Client2: connected
        Client2-->>-Registry: ready
    end
    
    Registry-->>-Registry: All servers connected
```

Sources: [src/application/services/ServerRegistryService.ts:40-110]()

### ToolsParserService

The `ToolsParserService` is responsible for aggregating tool schemas from all registered MCP servers and transforming them into a unified tool catalog.

Sources: [src/application/services/ToolsParserService.ts:1-160]()

#### Key Responsibilities

1. **Tool Aggregation**: Collects tools from all connected MCP servers
2. **Schema Parsing**: Transforms MCP tool schemas into domain models
3. **Metadata Extraction**: Enriches tools with server ownership information
4. **Deduplication**: Handles naming conflicts across servers

Sources: [src/application/services/ToolsParserService.ts:10-30]()

#### Class Structure

```mermaid
classDiagram
    class ToolsParserService {
        -IServerRegistry serverRegistry
        +constructor(serverRegistry)
        +parseTools() Promise~Tool[]~
        -fetchToolsFromServer(server) Promise~Tool[]~
        -enrichToolWithMetadata(tool, server) Tool
    }
    
    class IToolsParser {
        <<interface>>
        +parseTools() Promise~Tool[]~
    }
    
    class Tool {
        +name string
        +description string
        +inputSchema object
        +serverName string
    }
    
    class IServerRegistry {
        <<interface>>
        +getAllServers() ServerConfig[]
    }
    
    ToolsParserService ..|> IToolsParser
    ToolsParserService --> IServerRegistry
    ToolsParserService --> Tool
```

Sources: [src/application/services/ToolsParserService.ts:15-50](), [src/domain/interfaces/IToolsParser.ts:1-15](), [src/domain/models/Tool.ts:1-25](), [src/domain/interfaces/IServerRegistry.ts:1-25]()

#### Key Methods

**parseTools(): Promise<Tool[]>**

Main entry point for tool aggregation:
1. Retrieves all registered servers from the registry
2. Fetches tools from each server in parallel
3. Enriches each tool with server metadata
4. Returns the unified tool catalog

Sources: [src/application/services/ToolsParserService.ts:40-70]()

**fetchToolsFromServer(server: ServerConfig): Promise<Tool[]>**

Retrieves the list of available tools from a specific MCP server by:
1. Obtaining the MCP client for the server
2. Calling the `listTools()` method on the client
3. Handling server-specific errors gracefully

Sources: [src/application/services/ToolsParserService.ts:75-95]()

**enrichToolWithMetadata(tool: any, serverName: string): Tool**

Transforms raw tool schemas from MCP servers into domain `Tool` objects with additional metadata:
- Adds `serverName` to identify tool ownership
- Validates and normalizes the input schema
- Preserves original tool properties

Sources: [src/application/services/ToolsParserService.ts:100-120]()

#### Tool Discovery Flow

```mermaid
sequenceDiagram
    participant Client
    participant McpOfMcps
    participant ToolsParser as ToolsParserService
    participant Registry as ServerRegistryService
    participant McpClient1 as McpClient (Server1)
    participant McpClient2 as McpClient (Server2)

    Client->>+McpOfMcps: tools/list request
    McpOfMcps->>+ToolsParser: parseTools()
    ToolsParser->>+Registry: getAllServers()
    Registry-->>-ToolsParser: [Server1Config, Server2Config]
    
    par Fetch from Server 1
        ToolsParser->>+McpClient1: listTools()
        McpClient1-->>-ToolsParser: [tool1, tool2]
    and Fetch from Server 2
        ToolsParser->>+McpClient2: listTools()
        McpClient2-->>-ToolsParser: [tool3, tool4]
    end
    
    ToolsParser->>ToolsParser: enrichToolWithMetadata(tool1, "Server1")
    ToolsParser->>ToolsParser: enrichToolWithMetadata(tool2, "Server1")
    ToolsParser->>ToolsParser: enrichToolWithMetadata(tool3, "Server2")
    ToolsParser->>ToolsParser: enrichToolWithMetadata(tool4, "Server2")
    
    ToolsParser-->>-McpOfMcps: [enrichedTools]
    McpOfMcps-->>-Client: tools/list response
```

Sources: [src/application/services/ToolsParserService.ts:40-120](), [src/presentation/McpOfMcps.ts:50-60]()

## Domain Layer

### Core Interfaces

The domain layer defines the contracts that application and infrastructure components must implement, ensuring loose coupling and testability.

Sources: [src/domain/interfaces/IServerRegistry.ts](), [src/domain/interfaces/IToolsParser.ts](), [src/domain/interfaces/IToolCallHandler.ts]()

#### IServerRegistry

Defines the contract for managing MCP server registrations and connections.

```typescript
interface IServerRegistry {
  registerServer(config: ServerConfig): void;
  getAllServers(): ServerConfig[];
  getServerByName(name: string): ServerConfig | undefined;
  connectAll(): Promise<void>;
}
```

**Key Methods:**
- `registerServer`: Adds a new server configuration to the registry
- `getAllServers`: Returns all registered server configurations
- `getServerByName`: Looks up a specific server by name
- `connectAll`: Establishes connections to all registered servers

Sources: [src/domain/interfaces/IServerRegistry.ts:1-25]()

#### IToolsParser

Defines the contract for tool aggregation and parsing services.

```typescript
interface IToolsParser {
  parseTools(): Promise<Tool[]>;
}
```

**Key Methods:**
- `parseTools`: Aggregates and parses tools from all registered servers into a unified catalog

Sources: [src/domain/interfaces/IToolsParser.ts:1-15]()

#### IToolCallHandler

Defines the contract for tool execution handlers.

```typescript
interface IToolCallHandler {
  handleCall(toolName: string, args: any): Promise<ToolCallResult>;
}
```

**Key Methods:**
- `handleCall`: Routes and executes a tool call on the appropriate server, returning the result

Sources: [src/domain/interfaces/IToolCallHandler.ts:1-15]()

### Domain Models

#### ServerConfig

Represents the configuration required to connect to an MCP server.

```typescript
interface ServerConfig {
  name: string;
  command: string;
  args?: string[];
  env?: Record<string, string>;
}
```

**Properties:**
- `name`: Unique identifier for the server
- `command`: Executable command to start the server process
- `args`: Optional command-line arguments
- `env`: Optional environment variables

Sources: [src/domain/models/ServerConfig.ts:1-20]()

#### Tool

Represents a unified tool schema with server ownership metadata.

```typescript
interface Tool {
  name: string;
  description?: string;
  inputSchema: {
    type: string;
    properties?: Record<string, any>;
    required?: string[];
  };
  serverName: string;
}
```

**Properties:**
- `name`: Tool identifier
- `description`: Human-readable tool description
- `inputSchema`: JSON Schema for tool input validation
- `serverName`: The MCP server that provides this tool

Sources: [src/domain/models/Tool.ts:1-25]()

## Infrastructure Layer

### McpClient

The `McpClient` provides low-level communication with individual MCP servers using the stdio transport mechanism.

Sources: [src/infrastructure/mcp/McpClient.ts:1-140]()

#### Key Responsibilities

1. **Connection Management**: Establishes and maintains stdio-based connections to MCP servers
2. **Protocol Communication**: Implements MCP protocol method calls
3. **Error Handling**: Translates transport errors into domain exceptions
4. **Resource Cleanup**: Manages process lifecycle and cleanup

Sources: [src/infrastructure/mcp/McpClient.ts:10-30]()

#### Class Structure

```mermaid
classDiagram
    class McpClient {
        -Client client
        -StdioClientTransport transport
        -ServerConfig config
        -boolean connected
        +constructor(config)
        +connect() Promise~void~
        +disconnect() Promise~void~
        +listTools() Promise~Tool[]~
        +callTool(name, args) Promise~any~
        -ensureConnected() void
    }
    
    class ServerConfig {
        +name string
        +command string
        +args string[]
        +env object
    }
    
    McpClient --> ServerConfig
```

Sources: [src/infrastructure/mcp/McpClient.ts:15-50](), [src/domain/models/ServerConfig.ts:1-20]()

#### Key Methods

**connect(): Promise<void>**

Establishes a connection to the MCP server:
1. Creates a stdio transport with the configured command and arguments
2. Initializes the MCP client with the transport
3. Marks the connection as active

Sources: [src/infrastructure/mcp/McpClient.ts:40-60]()

**listTools(): Promise<Tool[]>**

Calls the `tools/list` method on the connected MCP server and returns the available tools.

Sources: [src/infrastructure/mcp/McpClient.ts:70-80]()

**callTool(name: string, args: any): Promise<any>**

Executes a tool on the connected MCP server:
1. Validates connection state
2. Invokes the `tools/call` method with tool name and arguments
3. Returns the raw result from the server

Sources: [src/infrastructure/mcp/McpClient.ts:85-105]()

**disconnect(): Promise<void>**

Closes the connection and cleans up resources:
1. Closes the client connection
2. Terminates the server process
3. Marks the connection as inactive

Sources: [src/infrastructure/mcp/McpClient.ts:110-125]()

## Component Interactions

### Complete Request Flow

The following diagram illustrates the complete lifecycle of a tool call request through all architectural layers:

```mermaid
graph TD
    A[AI Agent Client] --> B[McpOfMcps Presentation Layer]
    B --> C{Request Type}
    
    C -->|tools/list| D[ToolsParserService]
    C -->|tools/call| E[ToolCallHandler]
    
    D --> F[ServerRegistryService]
    E --> F
    
    F --> G[ServerConfig Registry]
    F --> H[McpClient Pool]
    
    H --> I[McpClient 1]
    H --> J[McpClient 2]
    H --> K[McpClient N]
    
    I --> L[External MCP Server 1]
    J --> M[External MCP Server 2]
    K --> N[External MCP Server N]
    
    L --> O[Tool Results]
    M --> O
    N --> O
    
    O --> P[Aggregated Response]
    P --> A
```

Sources: [src/presentation/McpOfMcps.ts](), [src/application/handlers/ToolCallHandler.ts](), [src/application/services/ServerRegistryService.ts](), [src/application/services/ToolsParserService.ts](), [src/infrastructure/mcp/McpClient.ts]()

### Dependency Injection Pattern

The system uses constructor-based dependency injection to achieve loose coupling between components:

```mermaid
graph TD
    A[Main Entry Point] --> B[Create ServerRegistryService]
    A --> C[Create ToolsParserService]
    A --> D[Create ToolCallHandler]
    
    B --> C
    B --> D
    
    C --> E[Create McpOfMcps]
    D --> E
    
    E --> F[Start Meta-Server]
```

This pattern allows:
- Easy testing through mock implementations
- Runtime configuration flexibility
- Clear separation of concerns
- Interface-based contracts

Sources: [src/presentation/McpOfMcps.ts:15-25](), [src/application/handlers/ToolCallHandler.ts:10-20](), [src/application/services/ToolsParserService.ts:15-25]()

## Key Design Patterns

### Repository Pattern

The `ServerRegistryService` implements the repository pattern, providing a centralized abstraction for server configuration storage and retrieval.

Sources: [src/application/services/ServerRegistryService.ts:15-65]()

### Facade Pattern

The `McpOfMcps` class implements the facade pattern, providing a simplified interface to the complex subsystem of multiple MCP servers.

Sources: [src/presentation/McpOfMcps.ts:10-80]()

### Strategy Pattern

The `IToolCallHandler` interface enables different strategies for tool execution, allowing for extensions like caching, rate limiting, or direct execution.

Sources: [src/domain/interfaces/IToolCallHandler.ts:1-15]()

## Error Handling Architecture

Error handling flows through the layers with appropriate transformations:

```mermaid
graph TD
    A[Infrastructure Error] --> B[McpClient catches]
    B --> C[Domain Exception]
    C --> D[Application Handler]
    D --> E[Formatted Error Result]
    E --> F[Presentation Layer]
    F --> G[MCP Error Response]
    G --> H[Client]
```

Each layer is responsible for:
- **Infrastructure**: Catching transport and protocol errors
- **Application**: Converting to domain-appropriate errors
- **Presentation**: Formatting errors for MCP protocol compliance

Sources: [src/infrastructure/mcp/McpClient.ts:85-105](), [src/application/handlers/ToolCallHandler.ts:45-70](), [src/presentation/McpOfMcps.ts:65-80]()

## Component Lifecycle

The following sequence diagram shows the complete initialization and operation lifecycle:

```mermaid
sequenceDiagram
    participant Main
    participant Registry as ServerRegistryService
    participant Parser as ToolsParserService
    participant Handler as ToolCallHandler
    participant Presentation as McpOfMcps
    participant Client as McpClient

    Main->>+Registry: new ServerRegistryService()
    Registry-->>-Main: registry instance
    
    Main->>+Parser: new ToolsParserService(registry)
    Parser-->>-Main: parser instance
    
    Main->>+Handler: new ToolCallHandler(registry)
    Handler-->>-Main: handler instance
    
    Main->>+Presentation: new McpOfMcps(config)
    Presentation-->>-Main: server instance
    
    Main->>Registry: registerServer(config1)
    Main->>Registry: registerServer(config2)
    
    Main->>+Presentation: start()
    Presentation->>+Registry: connectAll()
    
    par Connect Server 1
        Registry->>+Client: connect()
        Client-->>-Registry: connected
    and Connect Server 2
        Registry->>+Client: connect()
        Client-->>-Registry: connected
    end
    
    Registry-->>-Presentation: all connected
    Presentation-->>-Main: server running
```

Sources: [src/presentation/McpOfMcps.ts:15-40](), [src/application/services/ServerRegistryService.ts:40-110]()

## Summary

The MCP of MCPs component architecture demonstrates a well-structured, layered design that promotes separation of concerns, testability, and maintainability. Key architectural highlights include:

- **Layered Architecture**: Clear separation between presentation, application, domain, and infrastructure concerns
- **Dependency Injection**: Constructor-based injection enables loose coupling and testability
- **Interface-Driven Design**: Domain interfaces define contracts implemented by application and infrastructure layers
- **Scalable Server Management**: Registry pattern supports dynamic registration and management of multiple MCP servers
- **Unified Tool Discovery**: Parser service aggregates tools across all servers into a single catalog
- **Efficient Tool Execution**: Handler service routes calls to appropriate servers with minimal overhead

The architecture successfully achieves the project's goal of merging multiple MCP servers into a single smart endpoint while maintaining flexibility for future extensions and optimizations.

Sources: [src/presentation/McpOfMcps.ts](), [src/application/handlers/ToolCallHandler.ts](), [src/application/services/ServerRegistryService.ts](), [src/application/services/ToolsParserService.ts](), [src/domain/interfaces/IServerRegistry.ts](), [src/domain/interfaces/IToolsParser.ts](), [src/domain/interfaces/IToolCallHandler.ts](), [src/domain/models/ServerConfig.ts](), [src/domain/models/Tool.ts](), [src/infrastructure/mcp/McpClient.ts]()