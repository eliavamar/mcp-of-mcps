# Server Registry and Connection Lifecycle

The Server Registry and Connection Lifecycle subsystem is the backbone of `mcp-of-mcps`, responsible for discovering, connecting to, and maintaining metadata about all configured child MCP servers. It provides a unified, in-memory registry of active servers and their tools, while also persisting tool schemas to a backing database and cleaning up stale entries automatically. This subsystem sits between the raw transport layer (stdio connections to child processes) and the higher-level application services (vector search, sandbox execution), ensuring that every other part of the system has a consistent, authoritative view of available tools.

The subsystem is composed of two primary classes — `ConnectionManager` and `ServerRegistryService` — backed by clearly defined interfaces (`IConnectionManager` and `IServerRegistry`). This separation of concerns enables dependency injection and independent testability of each layer.

---

## Architecture Overview

The following diagram illustrates the high-level component relationships within the Server Registry and Connection Lifecycle subsystem.

```mermaid
graph TD
    A[McpOfMcps<br/>Presentation Layer] --> B[ServerRegistryService]
    B --> C[IConnectionManager]
    B --> D[IServersToolDatabase]
    C --> E[ConnectionManager]
    E --> F[StdioClientTransport]
    F --> G[Child MCP Server<br/>Process]
    B --> H[In-Memory Registry<br/>serversInfo Map]
    D --> I[Persistent Tool<br/>Database]
```

Sources: [src/presentation/McpOfMcps.ts:1-50](../../../src/presentation/McpOfMcps.ts#L1-L50), [src/application/services/ServerRegistryService.ts:1-30](../../../src/application/services/ServerRegistryService.ts#L1-L30), [src/infrastructure/connection/ConnectionManager.ts:1-20](../../../src/infrastructure/connection/ConnectionManager.ts#L1-L20)

---

## Key Components

| Component | Class / Interface | Responsibility |
|---|---|---|
| Connection Manager | `ConnectionManager` / `IConnectionManager` | Creates and stores `Client` connections to child MCP servers via stdio transport |
| Server Registry | `ServerRegistryService` / `IServerRegistry` | Registers servers, fetches tools, syncs to DB, exposes server/tool lookup |
| Domain Types | `McpServerConnectionConfig`, `ServerInfo`, `StoredTool` | Data structures for configuration, runtime state, and persistence |
| Presentation Orchestrator | `McpOfMcps` | Drives the initialization sequence; delegates to registry and other services |
| Tool Database | `IServersToolDatabase` | Persists tool output schemas; used for orphan cleanup and schema caching |

Sources: [src/interfaces/IConnectionManager.ts](../../../src/interfaces/IConnectionManager.ts), [src/interfaces/IServerRegistry.ts](../../../src/interfaces/IServerRegistry.ts), [src/domain/types.ts](../../../src/domain/types.ts), [src/presentation/McpOfMcps.ts](../../../src/presentation/McpOfMcps.ts)

---

## Domain Types

### `McpServerConnectionConfig`

Defines the configuration required to establish a connection to a single child MCP server.

```typescript
export interface McpServerConnectionConfig {
  name: string;
  command: string;
  args: string[];
  env?: Record<string, string>;
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | ✅ | Unique identifier for the server |
| `command` | `string` | ✅ | Executable command to launch the server process |
| `args` | `string[]` | ✅ | Command-line arguments passed to the process |
| `env` | `Record<string, string>` | ❌ | Optional environment variables for the subprocess |

Sources: [src/domain/types.ts:7-13](../../../src/domain/types.ts#L7-L13)

### `ServerInfo`

The runtime representation of a registered server, held in the in-memory registry.

```typescript
export interface ServerInfo {
  name: string;
  client: Client;
  tools: Tool[];
}
```

| Field | Type | Description |
|---|---|---|
| `name` | `string` | Server name (matches configuration) |
| `client` | `Client` | Active MCP SDK `Client` instance for RPC calls |
| `tools` | `Tool[]` | List of tools fetched from the server at registration time |

Sources: [src/domain/types.ts:18-22](../../../src/domain/types.ts#L18-L22)

### `StoredTool`

The persistence model for tool metadata, written to the tool database during registration.

| Field | Type | Description |
|---|---|---|
| `id` | `number` (optional) | Auto-increment primary key |
| `serverName` | `string` | Owning MCP server name |
| `toolName` | `string` | Original tool name from server |
| `outputSchema` | `string` (optional) | JSON-serialized output schema |
| `originalOutputSchema` | `boolean` | Whether the schema came directly from the server |
| `lastUpdated` | `number` | Unix timestamp of last sync |

Sources: [src/domain/types.ts:45-53](../../../src/domain/types.ts#L45-L53)

---

## Connection Management

### `ConnectionManager`

`ConnectionManager` implements `IConnectionManager` and is responsible for the low-level lifecycle of each child server connection. It maintains a private `Map<string, Client>` keyed by server name.

```typescript
private connections: Map<string, Client> = new Map();
```

Sources: [src/infrastructure/connection/ConnectionManager.ts:12](../../../src/infrastructure/connection/ConnectionManager.ts#L12)

#### Creating a Connection

The `createConnection` method performs the following steps:

1. **Idempotency check** — If a connection for the given name already exists, it is returned immediately without creating a duplicate.
2. **Transport creation** — A `StdioClientTransport` is instantiated with the command, args, env, and `stderr: "pipe"` to capture child process error output.
3. **Client instantiation** — An MCP SDK `Client` is created with a name derived from the server config (`{name}-client`) and version `"1.0.0"`.
4. **Connection** — `client.connect(transport)` establishes the stdio channel to the child process.
5. **Storage** — The connected client is stored in the internal map.

```typescript
const transport = new StdioClientTransport({
  command: config.command,
  args: config.args,
  env: config.env,
  stderr: "pipe",
});

const client = new Client(
  { name: `${config.name}-client`, version: "1.0.0" },
  { capabilities: {} }
);

await client.connect(transport);
this.connections.set(config.name, client);
```

Sources: [src/infrastructure/connection/ConnectionManager.ts:25-55](../../../src/infrastructure/connection/ConnectionManager.ts#L25-L55)

#### `IConnectionManager` Interface

| Method | Signature | Description |
|---|---|---|
| `createConnection` | `(config: McpServerConnectionConfig) => Promise<Client>` | Creates and stores a new stdio connection |
| `getConnection` | `(serverName: string) => Client \| undefined` | Retrieves an existing connection by name |
| `getAllConnections` | `() => Map<string, Client>` | Returns a copy of all active connections |
| `getConnectionCount` | `() => number` | Returns the count of active connections |

Sources: [src/interfaces/IConnectionManager.ts:8-32](../../../src/interfaces/IConnectionManager.ts#L8-L32)

---

## Server Registry Service

### `ServerRegistryService`

`ServerRegistryService` implements `IServerRegistry` and acts as the central coordinator for server state. It holds an in-memory `Map<string, ServerInfo>` and orchestrates tool fetching, database synchronization, and orphan cleanup.

```typescript
private serversInfo: Map<string, ServerInfo> = new Map();
private connectionManager: IConnectionManager;
private toolDatabase: IServersToolDatabase;
```

Sources: [src/application/services/ServerRegistryService.ts:16-19](../../../src/application/services/ServerRegistryService.ts#L16-L19)

Both dependencies are injected via the constructor, enabling straightforward unit testing with mock implementations.

Sources: [src/application/services/ServerRegistryService.ts:26-30](../../../src/application/services/ServerRegistryService.ts#L26-L30)

### `IServerRegistry` Interface

| Method | Signature | Description |
|---|---|---|
| `createConnections` | `(configs: McpServerConnectionConfig[]) => Promise<void>` | Delegates batch connection creation to `ConnectionManager` |
| `registerServer` | `(serverName: string) => Promise<void>` | Registers a single server by name |
| `registerAllServers` | `() => Promise<void>` | Registers all servers with active connections |
| `getServer` | `(serverName: string) => ServerInfo \| undefined` | Retrieves runtime server info |
| `getClient` | `(serverName: string) => Client \| undefined` | Retrieves the MCP client for a server |
| `getAllServers` | `() => Map<string, ServerInfo>` | Returns the full registry map |
| `getTool` | `(serverName: string, toolName: string) => Tool \| undefined` | Looks up a specific tool by server and name |
| `getTotalToolCount` | `() => number` | Sums tools across all registered servers |

Sources: [src/interfaces/IServerRegistry.ts:10-55](../../../src/interfaces/IServerRegistry.ts#L10-L55)

---

## Connection and Registration Lifecycle

The full lifecycle — from configuration to a ready registry — is driven by `McpOfMcps.initializeComponents()` and proceeds in a strict sequential order.

```mermaid
sequenceDiagram
    participant App as McpOfMcps
    participant Reg as ServerRegistryService
    participant Conn as ConnectionManager
    participant Child as Child MCP Server
    participant DB as ToolDatabase
    participant VS as VectorStore

    App->>DB: initialize()
    DB-->>App: ready

    App->>Reg: createConnections(configs)
    Reg->>Conn: createConnection(config) [per server]
    Conn->>Child: StdioClientTransport connect
    Child-->>Conn: connected
    Conn-->>Reg: Client instance

    App->>Reg: registerAllServers()
    loop For each connection
        Reg->>Conn: getConnection(serverName)
        Conn-->>Reg: Client
        Reg->>Child: client.listTools()
        Child-->>Reg: Tool[]
        Reg->>DB: syncToolsToDatabase(serverName, tools)
        DB-->>Reg: synced
        Reg->>Reg: serversInfo.set(serverName, ServerInfo)
    end
    Reg->>DB: cleanupOrphanedServers()
    DB-->>Reg: orphans removed

    App->>VS: initialize()
    VS-->>App: ready
    App->>VS: indexTools(getAllServers())
    VS-->>App: indexed
```

Sources: [src/presentation/McpOfMcps.ts:120-155](../../../src/presentation/McpOfMcps.ts#L120-L155), [src/application/services/ServerRegistryService.ts:62-100](../../../src/application/services/ServerRegistryService.ts#L62-L100)

### Step-by-Step Breakdown

#### 1. Database Initialization
Before any connections are attempted, the tool database is initialized to ensure the persistence layer is ready to accept reads and writes.

Sources: [src/presentation/McpOfMcps.ts:127](../../../src/presentation/McpOfMcps.ts#L127)

#### 2. Batch Connection Creation
`serverRegistry.createConnections(this.config)` iterates over all server configurations and calls `connectionManager.createConnection(config)` for each, in parallel. Failures for individual servers are caught and logged without halting the overall process.

```typescript
const connectionPromises = configs.map(config =>
  this.connectionManager.createConnection(config).catch(error => {
    console.error(`Failed to create connection for ${config.name}:`, error);
  })
);
await Promise.all(connectionPromises);
```

Sources: [src/application/services/ServerRegistryService.ts:107-114](../../../src/application/services/ServerRegistryService.ts#L107-L114)

#### 3. Server Registration
`registerAllServers()` iterates over all active connections and calls `registerServer(serverName)` for each, also in parallel. Each individual registration failure is caught and logged.

Sources: [src/application/services/ServerRegistryService.ts:62-82](../../../src/application/services/ServerRegistryService.ts#L62-L82)

#### 4. Single Server Registration (`registerServer`)

For each server, `registerServer` performs:

1. **Duplicate guard** — Throws if the server is already registered.
2. **Connection lookup** — Retrieves the `Client` from `ConnectionManager`; throws if not found.
3. **Tool fetching** — Calls `fetchServerTools(client)`, which invokes `client.listTools()` and applies `convertToolName` to set each tool's `title` field.
4. **Database sync** — Calls `syncToolsToDatabase(serverName, tools)`.
5. **Registry storage** — Creates a `ServerInfo` object and stores it in `serversInfo`.

```typescript
const serverInfo: ServerInfo = {
  name: serverName,
  client: client,
  tools: tools,
};
this.serversInfo.set(serverName, serverInfo);
```

Sources: [src/application/services/ServerRegistryService.ts:36-68](../../../src/application/services/ServerRegistryService.ts#L36-L68)

---

## Tool Synchronization with the Database

After fetching tools from a child server, `syncToolsToDatabase` reconciles the live tool list against the persisted database state. This ensures the database always reflects the current state of each child server.

### Synchronization Logic

```mermaid
graph TD
    A[Get live tools<br/>from MCP server] --> B[Get stored tools<br/>from DB]
    B --> C{For each DB tool}
    C --> D{In live<br/>tool list?}
    D -->|No| E[Delete orphaned<br/>tool from DB]
    D -->|Yes| C
    E --> C
    C --> F{For each<br/>live tool}
    F --> G{Exists<br/>in DB?}
    G -->|No| H[Save new tool<br/>to DB]
    G -->|Yes| I{Has output<br/>schema?}
    I -->|Yes| J[Update schema<br/>in DB]
    I -->|No| K[Load schema<br/>from DB into tool]
    H --> F
    J --> F
    K --> F
```

Sources: [src/application/services/ServerRegistryService.ts:160-215](../../../src/application/services/ServerRegistryService.ts#L160-L215)

### Key Behaviors

| Scenario | Action |
|---|---|
| Tool in DB but not in live server | Deleted from DB (orphan cleanup) |
| New tool not yet in DB | Saved as `StoredTool` with output schema if present |
| Existing tool with server-provided output schema | Schema updated in DB |
| Existing tool without server-provided output schema | Schema loaded from DB into the in-memory `Tool` object |

> **Note:** Only the `outputSchema` field is persisted. The `StoredTool` record does not store input schemas or other tool metadata.

Sources: [src/application/services/ServerRegistryService.ts:160-215](../../../src/application/services/ServerRegistryService.ts#L160-L215), [src/domain/types.ts:45-53](../../../src/domain/types.ts#L45-L53)

---

## Orphaned Server Cleanup

After all servers are registered, `cleanupOrphanedServers()` is called to remove entries from the database that correspond to servers no longer present in the active configuration.

```mermaid
graph TD
    A[Get all server names<br/>from DB] --> B[Get configured<br/>server names]
    B --> C{For each<br/>DB server name}
    C --> D{In configured<br/>servers?}
    D -->|No| E[Delete server tools<br/>from DB]
    D -->|Yes| C
    E --> C
```

Sources: [src/application/services/ServerRegistryService.ts:86-100](../../../src/application/services/ServerRegistryService.ts#L86-L100)

This cleanup runs once per startup, after all registrations complete, preventing unbounded growth of the database as server configurations change over time.

---

## Tool Name Conversion

During tool fetching, each tool's `title` field is set using `convertToolName(tool.name)`. This conversion is applied to avoid JavaScript syntax errors when tool names are used as identifiers within the sandboxed code execution environment.

```typescript
private async fetchServerTools(client: Client): Promise<Tool[]> {
  const response = await client.listTools();
  response.tools.forEach(tool => tool.title = convertToolName(tool.name));
  return response.tools;
}
```

Sources: [src/application/services/ServerRegistryService.ts:148-153](../../../src/application/services/ServerRegistryService.ts#L148-L153)

---

## Registry Query API

Once servers are registered, other application services query the registry using the following methods exposed by `IServerRegistry`:

| Method | Return Type | Description |
|---|---|---|
| `getServer(name)` | `ServerInfo \| undefined` | Full server info including client and tools |
| `getClient(name)` | `Client \| undefined` | Direct access to the MCP SDK client |
| `getAllServers()` | `Map<string, ServerInfo>` | Entire registry snapshot |
| `getTool(serverName, toolName)` | `Tool \| undefined` | Single tool lookup; throws if server not found |
| `getTotalToolCount()` | `number` | Aggregate tool count across all servers |

`getTool` throws an explicit error if the server is not found in the registry (as opposed to returning `undefined`), distinguishing between "server not found" and "tool not found" states.

Sources: [src/application/services/ServerRegistryService.ts:119-145](../../../src/application/services/ServerRegistryService.ts#L119-L145), [src/interfaces/IServerRegistry.ts:35-55](../../../src/interfaces/IServerRegistry.ts#L35-L55)

---

## Error Handling Strategy

The subsystem applies a consistent, layered error-handling strategy:

- **Connection creation failures** are caught per-server and logged; the batch operation continues for remaining servers.
- **Registration failures** are similarly caught per-server, allowing partial registration when some servers are unavailable.
- **`registerServer` itself** throws a typed `Error` with a descriptive message, which is caught by the caller in `registerAllServers`.
- **Database sync errors** per-tool are caught individually, ensuring a single bad tool does not abort the entire sync for a server.
- **Orphan cleanup errors** are caught at the operation level and logged without propagating.

Sources: [src/application/services/ServerRegistryService.ts:36-68](../../../src/application/services/ServerRegistryService.ts#L36-L68), [src/application/services/ServerRegistryService.ts:62-82](../../../src/application/services/ServerRegistryService.ts#L62-L82), [src/infrastructure/connection/ConnectionManager.ts:57-63](../../../src/infrastructure/connection/ConnectionManager.ts#L57-L63)

---

## Summary

The Server Registry and Connection Lifecycle subsystem provides `mcp-of-mcps` with a robust, fault-tolerant mechanism for discovering and maintaining connections to any number of child MCP servers. `ConnectionManager` handles the low-level stdio transport lifecycle, while `ServerRegistryService` builds on top of it to maintain an authoritative in-memory registry enriched with tool metadata. Database synchronization ensures output schemas persist across restarts and that stale entries are automatically pruned. The strict initialization sequence — database → connections → registration → vector indexing → sandbox setup — guarantees that all downstream consumers (vector search, sandboxed execution, tool routing) operate on a complete and consistent view of the available tool ecosystem.