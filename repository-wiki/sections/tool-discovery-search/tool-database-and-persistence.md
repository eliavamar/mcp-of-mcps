# Tool Database and Persistence

The Tool Database and Persistence layer provides durable, SQLite-backed storage for MCP tool metadata within the `mcp-of-mcps` meta-server. Its primary responsibility is to preserve output schema information across server restarts—particularly in cases where individual MCP servers return `undefined` for a tool's output schema—and to maintain a consistent, queryable record of all registered tools and their originating servers. This layer integrates tightly with the [Server Registry](#server-registry) and [Sandbox Execution](#sandbox-execution) subsystems to keep tool metadata synchronized and enriched at runtime.

---

## Architecture Overview

The persistence layer is structured around three core artifacts: the `IServersToolDatabase` interface, the `ServersToolDatabaseImpl` singleton implementation, and the `StoredTool` domain type. The `ServerRegistryService` orchestrates writes during server registration, while the `SandboxManagerImpl` triggers schema updates after live tool execution.

```mermaid
graph TD
    A[ServerRegistryService] -->|syncToolsToDatabase| B[IServersToolDatabase]
    C[SandboxManagerImpl] -->|updateOutputSchema| B
    B -->|implemented by| D[ServersToolDatabaseImpl]
    D -->|reads/writes| E[(mcps.db\nSQLite)]
    D -->|singleton| D
    F[StoredTool\nDomain Type] -->|data contract| D
```

Sources: [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts), [src/infrastructure/database/serversToolDatabaseImpl.ts](../../../src/infrastructure/database/serversToolDatabaseImpl.ts), [src/domain/types.ts](../../../src/domain/types.ts)

---

## Domain Types

### `StoredTool`

The `StoredTool` interface is the canonical data structure persisted to and retrieved from the database. It deliberately stores **only the output schema**, not the full tool definition (name, description, input schema), because those are always available from the live MCP server at startup.

```typescript
export interface StoredTool {
  id?: number;                    // Auto-increment primary key
  serverName: string;             // MCP server name
  toolName: string;               // Original tool name from server
  outputSchema?: string;          // JSON string of output schema (optional)
  originalOutputSchema: boolean;  // Whether output schema is original from server
  lastUpdated: number;            // Unix timestamp of last update
}
```

Sources: [src/domain/types.ts:46-53](../../../src/domain/types.ts#L46-L53)

### `DatabaseStats`

A summary type returned by `getStats()` for observability purposes.

| Field | Type | Description |
|---|---|---|
| `totalTools` | `number` | Total number of tool records in the database |
| `toolsByServer` | `Map<string, number>` | Per-server tool counts |
| `lastUpdate` | `number` | Unix timestamp of the most recently updated tool |

Sources: [src/domain/types.ts:62-66](../../../src/domain/types.ts#L62-L66)

---

## Database Implementation

### Singleton Pattern

`ServersToolDatabaseImpl` enforces the Singleton pattern to guarantee that only one SQLite connection exists for the lifetime of the process. This prevents concurrent write conflicts and ensures that in-memory state (initialized flag, connection handle) is shared across all consumers.

```typescript
static getInstance(): ServersToolDatabaseImpl {
  if (!ServersToolDatabaseImpl.instance) {
    ServersToolDatabaseImpl.instance = new ServersToolDatabaseImpl();
  }
  return ServersToolDatabaseImpl.instance;
}
```

A companion `destroy()` method closes the connection and clears the static reference, intended for testing and graceful shutdown scenarios.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:43-60](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L43-L60)

### Database File Location

The database file is stored at `.database/mcps.db` relative to the project root. The path is resolved at construction time using `import.meta.url` to compute an absolute path regardless of the working directory at runtime.

```typescript
private static readonly DEFAULT_DB_PATH = '.database/mcps.db';

private static resolveDbPath(dbPath: string): string {
  const __filename = fileURLToPath(import.meta.url);
  const __dirname = dirname(__filename);
  const projectRoot = path.resolve(__dirname, "../../../");
  return path.resolve(projectRoot, dbPath);
}
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:15-24](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L15-L24)

### Initialization

`initialize()` is idempotent—calling it multiple times on the same instance is a no-op after the first successful call. It creates the `.database/` directory if absent, opens the SQLite connection via `better-sqlite3`, and runs schema creation DDL.

```mermaid
graph TD
    A[initialize called] --> B{Already initialized?}
    B -->|Yes| C[Return early]
    B -->|No| D[Create .database/ dir]
    D --> E[Open SQLite connection]
    E --> F[createSchema]
    F --> G[Set initialized = true]
    G --> H[Log path]
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:62-77](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L62-L77)

---

## Database Schema

### Table: `tools`

The schema is created in `createSchema()` and uses `CREATE TABLE IF NOT EXISTS` to be safe on repeated initialization.

```sql
CREATE TABLE IF NOT EXISTS tools (
  id                   INTEGER PRIMARY KEY AUTOINCREMENT,
  serverName           TEXT    NOT NULL,
  toolName             TEXT    NOT NULL,
  outputSchema         TEXT,
  originalOutputSchema INTEGER NOT NULL,
  lastUpdated          INTEGER NOT NULL,
  UNIQUE(serverName, toolName)
);

CREATE INDEX IF NOT EXISTS idx_serverName ON tools(serverName);
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:82-100](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L82-L100)

### Column Reference

| Column | SQLite Type | Nullable | Description |
|---|---|---|---|
| `id` | `INTEGER` | No (auto) | Auto-increment primary key |
| `serverName` | `TEXT` | No | Name of the originating MCP server |
| `toolName` | `TEXT` | No | Tool name as reported by the MCP server |
| `outputSchema` | `TEXT` | Yes | JSON-serialized output schema string |
| `originalOutputSchema` | `INTEGER` | No | `1` = schema came from server; `0` = inferred from execution output |
| `lastUpdated` | `INTEGER` | No | Unix epoch milliseconds of last write |

> **Note:** `originalOutputSchema` is stored as an `INTEGER` (0/1) because SQLite has no native boolean type. It is mapped back to a TypeScript `boolean` on read via `Boolean(row.originalOutputSchema)`.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:82-100](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L82-L100), [src/infrastructure/database/serversToolDatabaseImpl.ts:130-140](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L130-L140)

### Index

A secondary index on `serverName` accelerates the common query patterns `getServerTools()` and `deleteServerTools()`, both of which filter by server.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:96-100](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L96-L100)

---

## IServersToolDatabase Interface

All consumers depend on the `IServersToolDatabase` abstraction, enabling the concrete implementation to be swapped (e.g., for in-memory test doubles) without changing application logic.

| Method | Signature | Description |
|---|---|---|
| `initialize` | `() => Promise<void>` | Create schema and open connection |
| `saveTool` | `(tool: StoredTool) => Promise<void>` | Insert or upsert a tool record |
| `getTool` | `(serverName, toolName) => Promise<StoredTool \| null>` | Fetch a single tool by composite key |
| `getServerTools` | `(serverName) => Promise<StoredTool[]>` | Fetch all tools for a server |
| `updateTool` | `(serverName, toolName, outputSchema, originalOutputSchema) => Promise<void>` | Update output schema fields |
| `getAllTools` | `() => Promise<StoredTool[]>` | Fetch every tool record |
| `deleteTool` | `(serverName, toolName) => Promise<void>` | Remove a single tool record |
| `deleteServerTools` | `(serverName) => Promise<void>` | Remove all tools for a server |
| `getAllServerNames` | `() => Promise<string[]>` | List distinct server names |
| `getStats` | `() => DatabaseStats` | Return aggregate statistics |
| `close` | `() => void` | Close the SQLite connection |

Sources: [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts)

---

## CRUD Operations

### Save (Upsert)

`saveTool()` uses an `INSERT ... ON CONFLICT DO UPDATE` statement (SQLite upsert) keyed on the `(serverName, toolName)` unique constraint. This ensures idempotent writes regardless of whether the tool already exists.

```typescript
const stmt = this.db.prepare(`
  INSERT INTO tools (serverName, toolName, outputSchema, originalOutputSchema, lastUpdated)
  VALUES (?, ?, ?, ?, ?)
  ON CONFLICT(serverName, toolName) DO UPDATE SET
    outputSchema = excluded.outputSchema,
    originalOutputSchema = excluded.originalOutputSchema,
    lastUpdated = excluded.lastUpdated
`);
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:103-120](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L103-L120)

### Read

`getTool()` and `getServerTools()` both use prepared statements and map raw SQLite rows back to `StoredTool` objects, converting the integer `originalOutputSchema` column to a boolean and treating a `null` `outputSchema` column as `undefined`.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:122-160](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L122-L160)

### Update

`updateTool()` targets only the three mutable fields (`outputSchema`, `originalOutputSchema`, `lastUpdated`) and automatically sets `lastUpdated` to `Date.now()`.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:162-180](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L162-L180)

### Delete

Two delete operations are provided:

- `deleteTool(serverName, toolName)` — removes a single tool record.
- `deleteServerTools(serverName)` — bulk-removes all tools for a server and logs the number of affected rows.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:195-215](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L195-L215)

---

## Tool Synchronization Lifecycle

### During Server Registration

When `ServerRegistryService.registerServer()` is called, it invokes `syncToolsToDatabase()` after fetching live tools from the MCP server. The sync logic follows a two-phase approach:

1. **Orphan deletion** — Tools present in the database but absent from the live server's tool list are deleted.
2. **Upsert / schema restoration** — For each live tool:
   - If **not in DB**: insert a new record with the server-provided output schema (or `undefined`).
   - If **already in DB** and the live server provides an output schema: update the record.
   - If **already in DB** and the live server returns no output schema: restore the previously persisted schema into the in-memory `Tool` object.

```mermaid
sequenceDiagram
    participant R as ServerRegistryService
    participant C as MCP Client
    participant DB as IServersToolDatabase

    R->>+C: listTools()
    C-->>-R: tools[]
    R->>+DB: getServerTools(serverName)
    DB-->>-R: dbTools[]
    loop Each dbTool not in live tools
        R->>DB: deleteTool(serverName, toolName)
    end
    loop Each live tool
        R->>+DB: getTool(serverName, toolName)
        DB-->>-R: existingTool | null
        alt Tool is new
            R->>DB: saveTool(storedTool)
        else Tool exists & has outputSchema
            R->>DB: updateTool(...)
        else Tool exists & no outputSchema
            R->>R: restore schema from DB into Tool
        end
    end
```

Sources: [src/application/services/ServerRegistryService.ts:133-180](../../../src/application/services/ServerRegistryService.ts#L133-L180)

### Orphaned Server Cleanup

After all servers are registered, `registerAllServers()` calls `cleanupOrphanedServers()`. This compares the set of server names in the database against the set of currently configured servers and bulk-deletes records for any server that no longer exists in the configuration.

```mermaid
graph TD
    A[registerAllServers] --> B[Register each server]
    B --> C[cleanupOrphanedServers]
    C --> D[getAllServerNames from DB]
    D --> E{For each DB server}
    E -->|In config| F[Keep]
    E -->|Not in config| G[deleteServerTools]
```

Sources: [src/application/services/ServerRegistryService.ts:86-101](../../../src/application/services/ServerRegistryService.ts#L86-L101)

---

## Schema Inference from Sandbox Execution

When a tool is executed inside the `SandboxManagerImpl`, the raw response is captured in an in-memory `toolOutputCache`. After execution completes, `updateOutputSchema()` iterates the cache and, for any tool whose `originalOutputSchema` flag is `false` (i.e., the server never provided a schema), derives a schema from the observed output via `convertOutputToSchema()` and persists it.

```mermaid
graph TD
    A[execute code in VM] --> B[Tool called in sandbox]
    B --> C[Response cached in toolOutputCache]
    C --> D[updateOutputSchema]
    D --> E{originalOutputSchema == false?}
    E -->|Yes| F[convertOutputToSchema]
    F --> G[toolDatabase.updateTool\noriginalOutputSchema=false]
    G --> H[Update in-memory ServerInfo]
    E -->|No| I[Skip - server schema preserved]
```

This mechanism ensures that output schemas are progressively enriched through real usage without overwriting schemas that were authoritatively provided by the server.

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:85-125](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L85-L125)

The sandbox accesses the database directly via the singleton:

```typescript
const toolDatabase = ServersToolDatabaseImpl.getInstance();
```

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:88](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L88)

---

## Statistics

`getStats()` executes three synchronous SQL queries against the live database and returns a `DatabaseStats` object. This is a synchronous method (not `async`) because `better-sqlite3` operates synchronously.

```typescript
getStats(): DatabaseStats {
  // Total tool count
  const totalStmt = this.db.prepare(`SELECT COUNT(*) as count FROM tools`);
  // Per-server breakdown
  const serverStmt = this.db.prepare(
    `SELECT serverName, COUNT(*) as count FROM tools GROUP BY serverName`
  );
  // Most recent update timestamp
  const lastUpdateStmt = this.db.prepare(
    `SELECT MAX(lastUpdated) as lastUpdate FROM tools`
  );
  // ...
}
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:231-265](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L231-L265)

---

## Class Diagram

```mermaid
classDiagram
    class IServersToolDatabase {
        <<interface>>
        +initialize() Promise~void~
        +saveTool(tool) Promise~void~
        +getTool(serverName, toolName) Promise~StoredTool~
        +getServerTools(serverName) Promise~StoredTool[]~
        +updateTool(serverName, toolName, schema, original) Promise~void~
        +getAllTools() Promise~StoredTool[]~
        +deleteTool(serverName, toolName) Promise~void~
        +deleteServerTools(serverName) Promise~void~
        +getAllServerNames() Promise~string[]~
        +getStats() DatabaseStats
        +close() void
    }

    class ServersToolDatabaseImpl {
        -instance$ ServersToolDatabaseImpl
        -db Database
        -dbPath string
        -initialized boolean
        +getInstance()$ ServersToolDatabaseImpl
        +destroy()$ void
        -createSchema() void
        -resolveDbPath(path)$ string
    }

    class StoredTool {
        +id? number
        +serverName string
        +toolName string
        +outputSchema? string
        +originalOutputSchema boolean
        +lastUpdated number
    }

    class DatabaseStats {
        +totalTools number
        +toolsByServer Map
        +lastUpdate number
    }

    class ServerRegistryService {
        -toolDatabase IServersToolDatabase
        +registerServer(name) Promise~void~
        -syncToolsToDatabase(name, tools) Promise~void~
        -cleanupOrphanedServers() Promise~void~
    }

    class SandboxManagerImpl {
        -updateOutputSchema() Promise~void~
    }

    IServersToolDatabase <|.. ServersToolDatabaseImpl
    ServersToolDatabaseImpl ..> StoredTool
    ServersToolDatabaseImpl ..> DatabaseStats
    ServerRegistryService --> IServersToolDatabase
    SandboxManagerImpl --> ServersToolDatabaseImpl
```

Sources: [src/interfaces/IToolDatabase.ts](../../../src/interfaces/IToolDatabase.ts), [src/infrastructure/database/serversToolDatabaseImpl.ts](../../../src/infrastructure/database/serversToolDatabaseImpl.ts), [src/domain/types.ts](../../../src/domain/types.ts), [src/application/services/ServerRegistryService.ts](../../../src/application/services/ServerRegistryService.ts), [src/infrastructure/sandbox/SandboxManagerImpl.ts](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts)

---

## Summary

The Tool Database and Persistence layer solves a specific and important problem: MCP servers frequently omit output schemas from their tool definitions, making downstream consumers—such as the vector search index and sandbox code generator—unable to reason about tool outputs. By persisting output schemas in a local SQLite database (`.database/mcps.db`) and implementing a two-source enrichment strategy (server-provided schemas at registration time, inferred schemas from sandbox execution), the system progressively builds a richer tool metadata store. The Singleton pattern on `ServersToolDatabaseImpl` ensures connection safety, while the `IServersToolDatabase` interface keeps all consumers decoupled from the storage technology. Orphan cleanup at both the tool and server level keeps the database consistent with the live configuration across restarts.