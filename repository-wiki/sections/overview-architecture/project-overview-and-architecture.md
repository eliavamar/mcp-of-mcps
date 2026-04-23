# Project Overview and Architecture

`mcp-of-mcps` is a **meta MCP (Model Context Protocol) server** that acts as a unified aggregation layer over multiple child MCP servers. Rather than requiring an AI agent to discover and connect to many individual MCP servers independently, `mcp-of-mcps` provides a single entry point with capabilities including unified tool discovery via semantic vector search, sandboxed code execution, and a persistent tool registry. It is published as the npm package `@dbestai/mcp-of-mcps` and is executed as a standalone CLI binary.

The project is structured around a clean **layered architecture** — presentation, application, infrastructure, and domain — with all dependencies wired together through a central factory and injected via constructor injection, ensuring testability and separation of concerns.

---

## High-Level Architecture

The system is composed of four distinct architectural layers, each with clearly defined responsibilities:

| Layer | Primary Classes | Responsibility |
|---|---|---|
| **Presentation** | `McpOfMcps` | Exposes the MCP protocol interface; routes tool calls |
| **Application** | `ToolCallHandler`, `ServerRegistryService`, `ToolsParserService` | Business logic, orchestration, validation |
| **Infrastructure** | `ConnectionManager`, `VectorStoreImpl`, `SandboxManagerImpl`, `ServersToolDatabaseImpl`, `EmbeddingsManager` | I/O, storage, sandboxing, embeddings |
| **Domain** | `types.ts` | Shared data structures and interfaces |
| **Config** | `AppFactory`, `ConfigLoader` | Wiring and configuration loading |

Sources: [src/config/AppFactory.ts](../../../src/config/AppFactory.ts), [src/presentation/McpOfMcps.ts](../../../src/presentation/McpOfMcps.ts), [src/domain/types.ts](../../../src/domain/types.ts)

The following diagram illustrates the overall system architecture and the relationships between layers:

```mermaid
graph TD
    CLI["CLI Entry Point\n(index.ts)"]
    CF["ConfigLoader"]
    AF["AppFactory"]
    
    subgraph Presentation
        MOM["McpOfMcps"]
        STDIO["StdioServerTransport"]
    end

    subgraph Application
        TCH["ToolCallHandler"]
        SRS["ServerRegistryService"]
        TPS["ToolsParserService"]
        AV["ArgsValidator"]
    end

    subgraph Infrastructure
        CM["ConnectionManager"]
        VS["VectorStoreImpl"]
        EM["EmbeddingsManager"]
        SM["SandboxManagerImpl"]
        DB["ServersToolDatabaseImpl"]
    end

    subgraph Domain
        TY["types.ts"]
    end

    CLI --> CF
    CLI --> AF
    AF --> MOM
    MOM --> STDIO
    MOM --> TCH
    MOM --> SRS
    MOM --> TPS
    TCH --> SRS
    TCH --> VS
    TCH --> SM
    SRS --> CM
    SRS --> DB
    VS --> EM
    AF --> CM
    AF --> VS
    AF --> SM
    AF --> DB
    AF --> SRS
    AF --> TPS
    AF --> TCH
```

Sources: [src/index.ts](../../../src/index.ts), [src/config/AppFactory.ts](../../../src/config/AppFactory.ts), [src/presentation/McpOfMcps.ts](../../../src/presentation/McpOfMcps.ts)

---

## Entry Point and Bootstrap Sequence

The application starts from `src/index.ts`, which performs three steps: load configuration, create all components via the factory, and start the server.

```typescript
const config = ConfigLoader.loadConfig();
const mcpServer = AppFactory.createMcpServer(config);
mcpServer.start().catch((error: Error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

Sources: [src/index.ts:5-11](../../../src/index.ts#L5-L11)

The `start()` method on `McpOfMcps` coordinates a multi-phase initialization sequence before accepting any MCP requests:

```mermaid
sequenceDiagram
    participant CLI as CLI (index.ts)
    participant MOM as McpOfMcps
    participant DB as ServersToolDatabase
    participant SR as ServerRegistry
    participant VS as VectorStore
    participant SB as SandboxManager
    participant TR as StdioTransport

    CLI->>+MOM: start()
    MOM->>+DB: initialize()
    DB-->>-MOM: ready
    MOM->>+SR: createConnections(config)
    SR-->>-MOM: connections established
    MOM->>+SR: registerAllServers()
    SR-->>-MOM: tools synced to DB
    MOM->>+VS: initialize()
    VS-->>-MOM: ready
    MOM->>+VS: indexTools(allServers)
    VS-->>-MOM: indexed
    MOM->>SB: initialize(allServers)
    MOM->>+TR: connect(transport)
    TR-->>-MOM: listening
    MOM-->>-CLI: server running
```

Sources: [src/presentation/McpOfMcps.ts:97-121](../../../src/presentation/McpOfMcps.ts#L97-L121)

---

## Dependency Injection and the AppFactory

All component wiring is performed in `AppFactory.createMcpServer()`, which follows a **manual dependency injection** pattern — no decorators or IoC container is used. Dependencies are instantiated in bottom-up order: infrastructure first, then application, then presentation.

```typescript
// Infrastructure layer
const connectionManager = new ConnectionManager();
const embeddingsManager = new EmbeddingsManager();
const vectorStore = new VectorStoreImpl(embeddingsManager, '.vector-index');
const sandboxManager = new SandboxManagerImpl('.sandbox');
const toolDatabase = ServersToolDatabaseImpl.getInstance();

// Application layer
const serverRegistry = new ServerRegistryService(connectionManager, toolDatabase);
const toolsParser = new ToolsParserService();
const toolCallHandler = new ToolCallHandler(
  serverRegistry, toolsParser, sandboxManager, vectorStore
);

// Presentation layer
return new McpOfMcps(config, toolCallHandler, serverRegistry, vectorStore,
  sandboxManager, toolsParser, toolDatabase);
```

Sources: [src/config/AppFactory.ts:16-40](../../../src/config/AppFactory.ts#L16-L40)

Key observations:
- `ServersToolDatabaseImpl` uses a **singleton pattern** (`getInstance()`), ensuring one shared database instance.
- `VectorStoreImpl` and `SandboxManagerImpl` receive filesystem paths (`.vector-index`, `.sandbox`) as configuration.
- All application-layer components depend only on **interfaces** (e.g., `IServerRegistry`, `IVectorStore`), not concrete implementations.

Sources: [src/config/AppFactory.ts](../../../src/config/AppFactory.ts), [src/presentation/McpOfMcps.ts:18-27](../../../src/presentation/McpOfMcps.ts#L18-L27)

---

## Presentation Layer: McpOfMcps

`McpOfMcps` is the top-level class responsible for hosting the MCP protocol interface. It wraps an `@modelcontextprotocol/sdk` `McpServer` instance and registers two request handlers:

| Handler | Schema | Purpose |
|---|---|---|
| `ListToolsRequestSchema` | `list_tools` | Returns the aggregated list of all available meta-tools |
| `CallToolRequestSchema` | `call_tool` | Routes tool invocations to the correct handler |

Sources: [src/presentation/McpOfMcps.ts:69-140](../../../src/presentation/McpOfMcps.ts#L69-L140)

### Tool Routing

The `CallToolRequestSchema` handler uses a `switch` statement to route incoming tool calls. Each route validates arguments via `ArgsValidator` before delegating to `ToolCallHandler`:

```mermaid
graph TD
    REQ["Incoming Tool Call"]
    SW{"Switch on\ntool name"}
    T1["get_mcps_servers_overview"]
    T2["get_tools_overview"]
    T3["semantic_search_tools"]
    T4["run_functions_code"]
    DEF["Default: not found"]
    VAL["ArgsValidator"]
    TCH["ToolCallHandler"]
    ERR["Return Error"]

    REQ --> SW
    SW --> T1
    SW --> T2
    SW --> T3
    SW --> T4
    SW --> DEF
    T2 --> VAL
    T3 --> VAL
    T4 --> VAL
    VAL -- valid --> TCH
    VAL -- invalid --> ERR
    T1 --> TCH
```

Sources: [src/presentation/McpOfMcps.ts:82-140](../../../src/presentation/McpOfMcps.ts#L82-L140)

### Exposed Meta-Tools

The server exposes the following tools to MCP clients:

| Tool Name | Description |
|---|---|
| `get_mcps_servers_overview` | Returns an overview of all registered child MCP servers |
| `get_tools_overview` | Returns tool listings for specified servers |
| `semantic_search_tools` | Performs vector-based semantic search across all tools |
| `run_functions_code` | Executes code in a sandboxed environment with access to server tools |

The `get_mcps_servers_overview` tool definition is dynamically generated at list-time, incorporating live server state from the registry.

Sources: [src/presentation/McpOfMcps.ts:71-80](../../../src/presentation/McpOfMcps.ts#L71-L80)

---

## Domain Model

The `domain/types.ts` file defines the core data structures shared across all layers:

```mermaid
classDiagram
    class McpServerConnectionConfig {
        +string name
        +string command
        +string[] args
        +Record env
    }

    class ServerInfo {
        +string name
        +Client client
        +Tool[] tools
    }

    class ToolWithMetadata {
        +string serverName
        +string toolName
        +string description
        +Tool tool
    }

    class SearchResult {
        +number score
    }

    class StoredTool {
        +number id
        +string serverName
        +string toolName
        +string outputSchema
        +boolean originalOutputSchema
        +number lastUpdated
    }

    class VectorSearchResult {
        +string serverName
        +string toolName
        +string description
        +number score
    }

    class DatabaseStats {
        +number totalTools
        +Map toolsByServer
        +number lastUpdate
    }

    ToolWithMetadata <|-- SearchResult
```

Sources: [src/domain/types.ts](../../../src/domain/types.ts)

Key types:

| Type | Purpose |
|---|---|
| `McpServerConnectionConfig` | Defines how to launch and connect to a child MCP server (command, args, env) |
| `ServerInfo` | Runtime representation of a connected server, including its live `Client` and discovered `Tool[]` |
| `StoredTool` | Persistent database record for a tool; stores only output schema to avoid redundancy |
| `ToolWithMetadata` | Enriches an SDK `Tool` with server provenance for internal routing |
| `SearchResult` | Extends `ToolWithMetadata` with a similarity `score` from vector search |
| `VectorSearchResult` | Lightweight search result for returning to callers |
| `DatabaseStats` | Aggregate statistics about the tool database |

Sources: [src/domain/types.ts](../../../src/domain/types.ts)

---

## Infrastructure Components

The infrastructure layer provides concrete implementations of all I/O and storage concerns:

| Component | Class | Interface | Storage Path |
|---|---|---|---|
| MCP connections | `ConnectionManager` | — | (in-memory) |
| Vector search | `VectorStoreImpl` | `IVectorStore` | `.vector-index` |
| Embeddings | `EmbeddingsManager` | — | (in-memory/model cache) |
| Sandboxed execution | `SandboxManagerImpl` | `ISandboxManager` | `.sandbox` |
| Tool database | `ServersToolDatabaseImpl` | `IServersToolDatabase` | (SQLite via better-sqlite3) |

Sources: [src/config/AppFactory.ts:16-26](../../../src/config/AppFactory.ts#L16-L26), [package.json](../../../package.json)

Key external dependencies used by the infrastructure layer:

| Package | Version | Use |
|---|---|---|
| `@modelcontextprotocol/sdk` | `^1.21.1` | MCP client/server protocol |
| `@xenova/transformers` | `^2.6.0` | Local embeddings model for vector search |
| `vectra` | `^0.9.0` | Local vector index storage |
| `better-sqlite3` | `^12.4.5` | Persistent SQLite tool database |
| `vm2` | `3.10.0` | Sandboxed JavaScript execution |
| `zod` | `^3.25.76` | Runtime argument validation schemas |

Sources: [package.json:18-27](../../../package.json#L18-L27)

---

## Interface Abstractions

All cross-layer dependencies are expressed through TypeScript interfaces, enabling the application layer to remain decoupled from infrastructure implementations:

| Interface | Implemented By | Purpose |
|---|---|---|
| `IServerRegistry` | `ServerRegistryService` | Manage child server connections and discovery |
| `IVectorStore` | `VectorStoreImpl` | Index and search tools via embeddings |
| `ISandboxManager` | `SandboxManagerImpl` | Execute tool-calling code in isolation |
| `IServersToolDatabase` | `ServersToolDatabaseImpl` | Persist and query tool metadata |
| `IToolsParser` | `ToolsParserService` | Format server/tool data for display |

Sources: [src/presentation/McpOfMcps.ts:9-14](../../../src/presentation/McpOfMcps.ts#L9-L14), [src/config/AppFactory.ts:1-10](../../../src/config/AppFactory.ts#L1-L10)

---

## Transport and Protocol

The server communicates exclusively over **stdio** using `StdioServerTransport` from the MCP SDK. This makes it suitable for embedding as a subprocess within MCP-compatible AI clients (e.g., Claude Desktop). The transport is connected only after all initialization phases have completed successfully.

```typescript
const transport = new StdioServerTransport();
await this.mcpServer.connect(transport);
```

The server declares its capabilities as `{ tools: {} }` and is identified as `"mcp-of-mcps"` version `"1.0.0"` in the MCP handshake.

Sources: [src/presentation/McpOfMcps.ts:51-66](../../../src/presentation/McpOfMcps.ts#L51-L66), [src/presentation/McpOfMcps.ts:124-126](../../../src/presentation/McpOfMcps.ts#L124-L126)

---

## Summary

`mcp-of-mcps` implements a well-structured, layered meta-server that aggregates any number of child MCP servers behind a single unified interface. The **presentation layer** handles MCP protocol concerns and argument validation; the **application layer** orchestrates business logic through injected service interfaces; and the **infrastructure layer** provides concrete implementations for connection management, SQLite-backed tool persistence, local vector search with transformer-based embeddings, and sandboxed code execution. The **`AppFactory`** acts as the composition root, wiring all components together without a framework, keeping the codebase explicit and testable. The domain model in `types.ts` provides a shared vocabulary of types that flows through all layers consistently.