# Domain Types and Interface Contracts

The `mcp-of-mcps` project establishes a well-defined type system and a set of interface contracts that form the backbone of its architecture. These definitions, located in `src/domain/types.ts` and the `src/interfaces/` directory, decouple the system's components by specifying precise data shapes and behavioral contracts — enabling independent implementation, testing, and substitution of each subsystem. Understanding these types and interfaces is essential for working with any part of the meta-MCP server.

---

## Domain Types

All shared data structures live in `src/domain/types.ts`. They are organized into four logical groups: server configuration and registry, vector search, tool persistence, and comparison/statistics utilities.

Sources: [src/domain/types.ts](../../../src/domain/types.ts)

### Server Configuration and Registry Types

These types describe how child MCP servers are configured and how their runtime state is tracked.

```typescript
export interface McpServerConnectionConfig {
  name: string;
  command: string;
  args: string[];
  env?: Record<string, string>;
}

export interface ServerInfo {
  name: string;
  client: Client;
  tools: Tool[];
}
```

Sources: [src/domain/types.ts:7-21](../../../src/domain/types.ts#L7-L21)

| Field | Type | Required | Description |
|---|---|---|---|
| `McpServerConnectionConfig.name` | `string` | ✅ | Unique identifier for the child server |
| `McpServerConnectionConfig.command` | `string` | ✅ | Executable command used to launch the server process |
| `McpServerConnectionConfig.args` | `string[]` | ✅ | Command-line arguments passed to the server process |
| `McpServerConnectionConfig.env` | `Record<string, string>` | ❌ | Optional environment variable overrides |
| `ServerInfo.name` | `string` | ✅ | Server name, mirrors the config name |
| `ServerInfo.client` | `Client` | ✅ | Live MCP SDK client instance for this server |
| `ServerInfo.tools` | `Tool[]` | ✅ | All tools discovered from this server at registration time |

Sources: [src/domain/types.ts:7-21](../../../src/domain/types.ts#L7-L21)

### Vector Search Types

These types support the semantic tool discovery layer, carrying both the raw tool data and its computed similarity score.

```typescript
export interface VectorSearchResult {
  serverName: string;
  toolName: string;
  description: string;
  score: number;
}

export interface ToolWithMetadata {
  serverName: string;
  toolName: string;
  description: string;
  tool: Tool;
}

export interface SearchResult extends ToolWithMetadata {
  score: number;
}
```

Sources: [src/domain/types.ts:24-46](../../../src/domain/types.ts#L24-L46)

`SearchResult` composes `ToolWithMetadata` with a `score` field, making it the primary return type for vector similarity queries. `VectorSearchResult` is a lighter projection used when the full `Tool` object is not required.

| Type | Extends | Key Addition |
|---|---|---|
| `VectorSearchResult` | — | Lightweight result: name, description, score |
| `ToolWithMetadata` | — | Includes the full `Tool` SDK object |
| `SearchResult` | `ToolWithMetadata` | Adds `score` for ranked results |

Sources: [src/domain/types.ts:24-46](../../../src/domain/types.ts#L24-L46)

### Tool Persistence Types

These types describe how tools are stored in and retrieved from the SQLite database. The database intentionally stores only the **output schema**, not the full tool definition.

```typescript
export interface StoredTool {
  id?: number;
  serverName: string;
  toolName: string;
  outputSchema?: string;
  originalOutputSchema: boolean;
  lastUpdated: number;
}
```

Sources: [src/domain/types.ts:49-57](../../../src/domain/types.ts#L49-L57)

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | ❌ | Auto-increment primary key assigned by the database |
| `serverName` | `string` | ✅ | Name of the originating MCP server |
| `toolName` | `string` | ✅ | Original tool name as reported by the server |
| `outputSchema` | `string` | ❌ | JSON-serialized output schema (may be absent) |
| `originalOutputSchema` | `boolean` | ✅ | `true` if the schema came directly from the server; `false` if synthesized |
| `lastUpdated` | `number` | ✅ | Unix timestamp of the most recent write |

Sources: [src/domain/types.ts:49-57](../../../src/domain/types.ts#L49-L57)

### Comparison and Statistics Types

These utility types support change-detection logic and operational observability.

```typescript
export interface ToolComparisonResult {
  hasChanges: boolean;
  changedFields: string[];
  shouldUpdate: boolean;
}

export interface DatabaseStats {
  totalTools: number;
  toolsByServer: Map<string, number>;
  lastUpdate: number;
}
```

Sources: [src/domain/types.ts:60-73](../../../src/domain/types.ts#L60-L73)

`ToolComparisonResult` is returned when comparing a live MCP tool against its persisted version, enabling selective updates. `DatabaseStats` provides a snapshot of the database's current state, broken down per server.

---

## Interface Contracts

Each major subsystem exposes a TypeScript interface that defines its public contract. Concrete implementations are injected at runtime, following the dependency inversion principle.

Sources: [src/interfaces/IServerRegistry.ts](../../../src/interfaces/IServerRegistry.ts), [src/interfaces/IConnectionManager.ts](../../../src/interfaces/IConnectionManager.ts), [src/interfaces/IVectorStore.ts](../../../src/interfaces/IVectorStore.ts), [src/interfaces/ISandboxManager.ts](../../../src/interfaces/ISandboxManager.ts), [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts), [src/interfaces/IToolsParser.ts](../../../src/interfaces/IToolsParser.ts)

### Interface Dependency Overview

The diagram below shows how the interfaces relate to each other and to the shared domain types.

```mermaid
graph TD
    DT["domain/types.ts"]
    ICM["IConnectionManager"]
    ISR["IServerRegistry"]
    IVS["IVectorStore"]
    ISM["ISandboxManager"]
    ITD["IServersToolDatabase"]
    ITP["IToolsParser"]

    DT -->|McpServerConnectionConfig| ICM
    DT -->|McpServerConnectionConfig\nServerInfo| ISR
    DT -->|ServerInfo\nSearchResult| IVS
    DT -->|ServerInfo| ISM
    DT -->|StoredTool\nDatabaseStats\nToolComparisonResult| ITD
    DT -->|ServerInfo| ITP

    ICM -->|Client| ISR
```

Sources: [src/interfaces/IConnectionManager.ts](../../../src/interfaces/IConnectionManager.ts), [src/interfaces/IServerRegistry.ts](../../../src/interfaces/IServerRegistry.ts), [src/interfaces/IVectorStore.ts](../../../src/interfaces/IVectorStore.ts), [src/interfaces/ISandboxManager.ts](../../../src/interfaces/ISandboxManager.ts), [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts), [src/interfaces/IToolsParser.ts](../../../src/interfaces/IToolsParser.ts)

---

### `IConnectionManager`

Responsible for creating and tracking raw transport-level connections to child MCP servers.

Sources: [src/interfaces/IConnectionManager.ts](../../../src/interfaces/IConnectionManager.ts)

| Method | Parameters | Return | Description |
|---|---|---|---|
| `createConnection` | `config: McpServerConnectionConfig` | `Promise<Client>` | Spawns a new MCP client connected to the given server |
| `getConnection` | `serverName: string` | `Client \| undefined` | Retrieves an existing connection by name |
| `getAllConnections` | — | `Map<string, Client>` | Returns all active connections |
| `getConnectionCount` | — | `number` | Returns the count of active connections |

Sources: [src/interfaces/IConnectionManager.ts:10-33](../../../src/interfaces/IConnectionManager.ts#L10-L33)

---

### `IServerRegistry`

Builds on `IConnectionManager` by adding tool discovery and a named server registry. It is the primary facade for accessing server capabilities.

Sources: [src/interfaces/IServerRegistry.ts](../../../src/interfaces/IServerRegistry.ts)

| Method | Parameters | Return | Description |
|---|---|---|---|
| `createConnections` | `configs: McpServerConnectionConfig[]` | `Promise<void>` | Batch-creates connections for all configured servers |
| `registerServer` | `serverName: string` | `Promise<void>` | Fetches tools and registers a single connected server |
| `registerAllServers` | — | `Promise<void>` | Registers every server that has an active connection |
| `getServer` | `serverName: string` | `ServerInfo \| undefined` | Looks up a server's full info by name |
| `getClient` | `serverName: string` | `Client \| undefined` | Returns only the MCP client for a server |
| `getAllServers` | — | `Map<string, ServerInfo>` | Returns the full registry map |
| `getTool` | `serverName: string, toolName: string` | `Tool \| undefined` | Finds a specific tool on a specific server |
| `getTotalToolCount` | — | `number` | Counts all tools across all registered servers |

Sources: [src/interfaces/IServerRegistry.ts:10-55](../../../src/interfaces/IServerRegistry.ts#L10-L55)

---

### `IVectorStore`

Manages the embedding-based semantic search index over all registered tools.

Sources: [src/interfaces/IVectorStore.ts](../../../src/interfaces/IVectorStore.ts)

| Method | Parameters | Return | Description |
|---|---|---|---|
| `initialize` | — | `Promise<void>` | Sets up the vector index and embedding model |
| `indexTools` | `servers: Map<string, ServerInfo>` | `Promise<void>` | Embeds and indexes all tools from all servers |
| `search` | `query: string, topK: number` | `Promise<SearchResult[]>` | Returns the top-K semantically similar tools |
| `reindexServer` | `serverName: string, serverInfo: ServerInfo` | `Promise<void>` | Refreshes the index for a single server |
| `getStats` | — | `{ totalTools: number }` | Reports the number of indexed tools |

Sources: [src/interfaces/IVectorStore.ts:7-37](../../../src/interfaces/IVectorStore.ts#L7-L37)

The `search` method returns `SearchResult[]` — the domain type that pairs full tool metadata with a similarity `score` — enabling callers to rank and filter results.

Sources: [src/interfaces/IVectorStore.ts:18-22](../../../src/interfaces/IVectorStore.ts#L18-L22), [src/domain/types.ts:44-46](../../../src/domain/types.ts#L44-L46)

---

### `ISandboxManager`

Provides a controlled JavaScript execution environment that has access to the registered MCP tools.

Sources: [src/interfaces/ISandboxManager.ts](../../../src/interfaces/ISandboxManager.ts)

| Method | Parameters | Return | Description |
|---|---|---|---|
| `initialize` | `servers: Map<string, ServerInfo>` | `void` | Configures the sandbox with available server tools |
| `execute` | `code: string` | `Promise<any>` | Runs arbitrary JavaScript and returns the result |

The `initialize` method accepts the same `Map<string, ServerInfo>` structure used throughout the system, ensuring the sandbox has a consistent view of available tools.

Sources: [src/interfaces/ISandboxManager.ts:8-20](../../../src/interfaces/ISandboxManager.ts#L8-L20)

---

### `IServersToolDatabase`

Defines persistence operations for the tool output-schema database. The interface enforces that only output schema data is stored — not the full tool definition.

Sources: [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts)

| Method | Parameters | Return | Description |
|---|---|---|---|
| `initialize` | — | `Promise<void>` | Creates schema, tables, and indexes |
| `saveTool` | `tool: StoredTool` | `Promise<void>` | Upserts a tool record |
| `getTool` | `serverName, toolName` | `Promise<StoredTool \| null>` | Fetches a single tool record |
| `getServerTools` | `serverName` | `Promise<StoredTool[]>` | Returns all tools for a server |
| `updateTool` | `serverName, toolName, outputSchema, originalOutputSchema` | `Promise<void>` | Updates schema fields with provenance tracking |
| `getAllTools` | — | `Promise<StoredTool[]>` | Returns every stored tool |
| `deleteTool` | `serverName, toolName` | `Promise<void>` | Removes a single tool record |
| `deleteServerTools` | `serverName` | `Promise<void>` | Removes all records for a server |
| `getAllServerNames` | — | `Promise<string[]>` | Lists all distinct server names in the database |
| `getStats` | — | `DatabaseStats` | Returns aggregate statistics |
| `close` | — | `void` | Closes the database connection |

Sources: [src/interfaces/IToolDatabase.ts:12-68](../../../src/interfaces/IToolDatabase.ts#L12-L68)

The `updateTool` signature explicitly separates `outputSchema` (the JSON string) from `originalOutputSchema` (a boolean provenance flag), directly reflecting the `StoredTool` design in `domain/types.ts`.

Sources: [src/interfaces/IToolDatabase.ts:39-46](../../../src/interfaces/IToolDatabase.ts#L39-L46), [src/domain/types.ts:49-57](../../../src/domain/types.ts#L49-L57)

---

### `IToolsParser`

Provides human- and machine-readable formatting of server and tool metadata, used for display and inspection purposes.

Sources: [src/interfaces/IToolsParser.ts](../../../src/interfaces/IToolsParser.ts)

| Method | Parameters | Return | Description |
|---|---|---|---|
| `getServersOverview` | `servers: Map<string, ServerInfo>` | `string` | Produces a tree-formatted text listing all servers and tools |
| `getToolsOverview` | `servers: Map<string, ServerInfo>, toolPaths: string[]` | `string` | Returns a JSON-stringified array of detailed tool info for given paths |

Tool paths passed to `getToolsOverview` follow the `"serverName/toolName"` convention, providing a namespaced addressing scheme consistent with how `ServerInfo` is keyed throughout the codebase.

Sources: [src/interfaces/IToolsParser.ts:8-20](../../../src/interfaces/IToolsParser.ts#L8-L20)

---

## Lifecycle and Data Flow

The following sequence diagram illustrates how the domain types flow through the system during startup and a tool search operation.

```mermaid
sequenceDiagram
    participant Config as Configuration
    participant CM as IConnectionManager
    participant SR as IServerRegistry
    participant VS as IVectorStore
    participant DB as IServersToolDatabase
    participant SB as ISandboxManager

    Config->>+CM: createConnection(McpServerConnectionConfig)
    CM-->>-SR: Client

    SR->>+SR: registerAllServers()
    SR-->>-SR: Map<string, ServerInfo>

    SR->>+VS: indexTools(Map<string, ServerInfo>)
    VS-->>-SR: void

    SR->>+DB: saveTool(StoredTool)
    DB-->>-SR: void

    SR->>+SB: initialize(Map<string, ServerInfo>)
    SB-->>-SR: void

    Note over VS: Tool search at runtime
    VS->>+VS: search(query, topK)
    VS-->>-VS: SearchResult[]
```

Sources: [src/interfaces/IConnectionManager.ts](../../../src/interfaces/IConnectionManager.ts), [src/interfaces/IServerRegistry.ts](../../../src/interfaces/IServerRegistry.ts), [src/interfaces/IVectorStore.ts](../../../src/interfaces/IVectorStore.ts), [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts), [src/interfaces/ISandboxManager.ts](../../../src/interfaces/ISandboxManager.ts)

---

## Type Relationship Diagram

The class diagram below captures the full structural relationships between all domain types and interfaces.

```mermaid
classDiagram
    class McpServerConnectionConfig {
        +string name
        +string command
        +string[] args
        +Record~string,string~ env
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

    class VectorSearchResult {
        +string serverName
        +string toolName
        +string description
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

    class ToolComparisonResult {
        +boolean hasChanges
        +string[] changedFields
        +boolean shouldUpdate
    }

    class DatabaseStats {
        +number totalTools
        +Map toolsByServer
        +number lastUpdate
    }

    class IConnectionManager {
        +createConnection()
        +getConnection()
        +getAllConnections()
        +getConnectionCount()
    }

    class IServerRegistry {
        +createConnections()
        +registerServer()
        +registerAllServers()
        +getServer()
        +getClient()
        +getAllServers()
        +getTool()
        +getTotalToolCount()
    }

    class IVectorStore {
        +initialize()
        +indexTools()
        +search()
        +reindexServer()
        +getStats()
    }

    class IServersToolDatabase {
        +initialize()
        +saveTool()
        +getTool()
        +updateTool()
        +getStats()
    }

    class ISandboxManager {
        +initialize()
        +execute()
    }

    class IToolsParser {
        +getServersOverview()
        +getToolsOverview()
    }

    SearchResult --|> ToolWithMetadata
    IConnectionManager ..> McpServerConnectionConfig : uses
    IServerRegistry ..> McpServerConnectionConfig : uses
    IServerRegistry ..> ServerInfo : produces
    IVectorStore ..> ServerInfo : consumes
    IVectorStore ..> SearchResult : returns
    ISandboxManager ..> ServerInfo : consumes
    IServersToolDatabase ..> StoredTool : manages
    IServersToolDatabase ..> DatabaseStats : returns
    IToolsParser ..> ServerInfo : consumes
```

Sources: [src/domain/types.ts](../../../src/domain/types.ts), [src/interfaces/IServerRegistry.ts](../../../src/interfaces/IServerRegistry.ts), [src/interfaces/IConnectionManager.ts](../../../src/interfaces/IConnectionManager.ts), [src/interfaces/IVectorStore.ts](../../../src/interfaces/IVectorStore.ts), [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts), [src/interfaces/ISandboxManager.ts](../../../src/interfaces/ISandboxManager.ts), [src/interfaces/IToolsParser.ts](../../../src/interfaces/IToolsParser.ts)

---

## Summary

The domain types in `src/domain/types.ts` and the interface contracts in `src/interfaces/` together form the foundational contract layer of `mcp-of-mcps`. `McpServerConnectionConfig` and `ServerInfo` serve as the universal currency passed between `IConnectionManager`, `IServerRegistry`, `IVectorStore`, `ISandboxManager`, and `IToolsParser`. The persistence layer is intentionally narrow: `StoredTool` and `IServersToolDatabase` track only output schemas and their provenance, keeping the database footprint minimal. By separating these contracts from their implementations, the project achieves a clean architecture where each subsystem — connection management, registry, vector search, sandboxing, persistence, and formatting — can evolve independently while remaining interoperable through the shared type system.