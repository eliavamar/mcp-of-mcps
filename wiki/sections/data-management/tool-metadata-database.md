# Tool Metadata Database

## Introduction

The Tool Metadata Database is a critical persistence layer in the MCP of MCPs project that stores and manages metadata for all tools discovered across multiple MCP servers. Built on better-sqlite3, this database provides fast, synchronous access to tool information including schemas, descriptions, server associations, and output type definitions. The database implements a singleton pattern to ensure consistency across the application and serves as the authoritative source for tool discovery, semantic search, and tool routing operations.

The database integrates tightly with the ServerRegistry for tool synchronization and the SandboxManager for tool execution, forming the backbone of the meta-server's tool management capabilities. It handles orphan cleanup when servers are removed, preserves complex output schemas, and maintains referential integrity between tools and their parent servers.

## Architecture Overview

The Tool Metadata Database follows a layered architecture pattern with a clear separation between interface definition and implementation.

```mermaid
graph TD
    A[IToolDatabase<br/>Interface] --> B[ServersToolDatabaseImpl<br/>Implementation]
    B --> C[better-sqlite3<br/>Database Engine]
    D[ServerRegistry] --> A
    E[SandboxManager] --> A
    F[Tool Sync<br/>Operations] --> B
    G[Orphan<br/>Cleanup] --> B
    H[Schema<br/>Preservation] --> B
```

The architecture separates concerns through the `IToolDatabase` interface, which defines the contract for database operations, and `ServersToolDatabaseImpl`, which provides the concrete implementation using SQLite.

Sources: [src/domain/interfaces/IToolDatabase.ts](), [src/infrastructure/database/serversToolDatabaseImpl.ts]()

## Database Schema

The database uses a single `tools` table with a comprehensive schema designed to capture all relevant tool metadata.

```mermaid
erDiagram
    tools {
        TEXT name PK
        TEXT description
        TEXT server_name
        TEXT input_schema
        TEXT output_schema
        INTEGER last_sync_timestamp
    }
```

### Schema Fields

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `name` | TEXT | PRIMARY KEY | Unique identifier for the tool across all servers |
| `description` | TEXT | - | Human-readable description of tool functionality |
| `server_name` | TEXT | - | Name of the MCP server providing this tool |
| `input_schema` | TEXT | JSON | Serialized JSON schema defining tool input parameters |
| `output_schema` | TEXT | JSON (optional) | Serialized JSON schema defining tool output structure |
| `last_sync_timestamp` | INTEGER | - | Unix timestamp of last synchronization with source server |

The schema is created with the `IF NOT EXISTS` clause to ensure idempotent initialization:

```sql
CREATE TABLE IF NOT EXISTS tools (
  name TEXT PRIMARY KEY,
  description TEXT,
  server_name TEXT,
  input_schema TEXT,
  output_schema TEXT,
  last_sync_timestamp INTEGER
)
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:23-31]()

## Singleton Pattern Implementation

The database implements a thread-safe singleton pattern to ensure only one database instance exists throughout the application lifecycle.

```mermaid
graph TD
    A[First Access] --> B{Instance<br/>Exists?}
    B -->|No| C[Create New<br/>Database]
    C --> D[Initialize<br/>Schema]
    D --> E[Return<br/>Instance]
    B -->|Yes| E
    F[Subsequent<br/>Access] --> B
```

The singleton is implemented through a private static `instance` variable and a public static `getInstance()` method:

```typescript
private static instance: ServersToolDatabaseImpl | null = null;

static getInstance(dbPath?: string): ServersToolDatabaseImpl {
  if (!ServersToolDatabaseImpl.instance) {
    if (!dbPath) {
      throw new Error("Database path must be provided for first initialization");
    }
    ServersToolDatabaseImpl.instance = new ServersToolDatabaseImpl(dbPath);
  }
  return ServersToolDatabaseImpl.instance;
}
```

The constructor is private to prevent direct instantiation, and the first call to `getInstance()` requires a database path parameter. Subsequent calls ignore the path parameter and return the existing instance.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:14-21, 33-41]()

## Core Database Operations

### Tool Synchronization

The `syncTools()` method performs bulk synchronization of tools from a specific server. This operation uses an UPSERT pattern (INSERT OR REPLACE) to handle both new tools and updates to existing tools atomically.

```mermaid
graph TD
    A[syncTools Called] --> B[Begin<br/>Transaction]
    B --> C{Tools Array<br/>Empty?}
    C -->|Yes| D[Commit &<br/>Return]
    C -->|No| E[Iterate<br/>Tools]
    E --> F[Serialize<br/>Schemas]
    F --> G[Execute<br/>UPSERT]
    G --> H{More<br/>Tools?}
    H -->|Yes| E
    H -->|No| I[Commit<br/>Transaction]
    I --> J[Return]
```

The synchronization process:

1. Begins a database transaction for atomicity
2. Iterates through each tool in the provided array
3. Serializes input and output schemas to JSON strings
4. Executes an INSERT OR REPLACE statement with current timestamp
5. Commits the transaction

```typescript
syncTools(serverName: string, tools: ToolInfo[]): void {
  const upsertStmt = this.db.prepare(`
    INSERT OR REPLACE INTO tools (name, description, server_name, input_schema, output_schema, last_sync_timestamp)
    VALUES (?, ?, ?, ?, ?, ?)
  `);

  const transaction = this.db.transaction((tools: ToolInfo[]) => {
    for (const tool of tools) {
      const inputSchemaJson = JSON.stringify(tool.inputSchema);
      const outputSchemaJson = tool.outputSchema ? JSON.stringify(tool.outputSchema) : null;
      const timestamp = Date.now();
      upsertStmt.run(tool.name, tool.description, serverName, inputSchemaJson, outputSchemaJson, timestamp);
    }
  });

  transaction(tools);
}
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:58-74]()

### Tool Retrieval

The database provides multiple methods for retrieving tool information with varying levels of detail.

#### Get All Tools

The `getAllTools()` method returns basic information for all tools without schema details:

```typescript
getAllTools(): { name: string; description: string; server: string }[] {
  const stmt = this.db.prepare("SELECT name, description, server_name FROM tools");
  const rows = stmt.all() as any[];
  return rows.map((row) => ({
    name: row.name,
    description: row.description,
    server: row.server_name,
  }));
}
```

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:43-50]()

#### Get Tool Details

The `getToolByName()` method retrieves complete tool information including deserialized schemas:

```typescript
getToolByName(name: string): ToolInfo | null {
  const stmt = this.db.prepare("SELECT * FROM tools WHERE name = ?");
  const row = stmt.get(name) as any;
  if (!row) return null;

  return {
    name: row.name,
    description: row.description,
    inputSchema: JSON.parse(row.input_schema),
    outputSchema: row.output_schema ? JSON.parse(row.output_schema) : undefined,
  };
}
```

This method parses the stored JSON schemas back into objects and handles optional output schemas gracefully.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:52-56]()

### Orphan Cleanup

The `removeToolsByServer()` method implements orphan cleanup by deleting all tools associated with a specific server when that server is removed from the registry.

```mermaid
graph TD
    A[Server Removed] --> B[removeToolsByServer<br/>Called]
    B --> C[Prepare DELETE<br/>Statement]
    C --> D[Execute with<br/>server_name]
    D --> E[Tools<br/>Deleted]
```

```typescript
removeToolsByServer(serverName: string): void {
  const stmt = this.db.prepare("DELETE FROM tools WHERE server_name = ?");
  stmt.run(serverName);
}
```

This ensures referential integrity and prevents stale tool metadata from persisting after a server is unregistered.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:76-79]()

## Data Types and Interfaces

### IToolDatabase Interface

The `IToolDatabase` interface defines the contract for all database implementations, ensuring consistency across the application.

```typescript
export interface IToolDatabase {
  getAllTools(): { name: string; description: string; server: string }[];
  getToolByName(name: string): ToolInfo | null;
  syncTools(serverName: string, tools: ToolInfo[]): void;
  removeToolsByServer(serverName: string): void;
}
```

This interface supports:
- **Discovery**: Listing all available tools
- **Routing**: Looking up tool details by name
- **Synchronization**: Bulk updating tools from servers
- **Cleanup**: Removing tools when servers disconnect

Sources: [src/domain/interfaces/IToolDatabase.ts:3-8]()

### ToolInfo Type

The `ToolInfo` type represents the complete metadata for a single tool:

```typescript
export type ToolInfo = {
  name: string;
  description: string;
  inputSchema: object;
  outputSchema?: object;
};
```

Key characteristics:
- `name` and `description` are required strings
- `inputSchema` is always present (tools must define their parameters)
- `outputSchema` is optional, supporting tools that don't provide structured output definitions

Sources: [src/domain/types.ts:3-8]()

## Integration with ServerRegistry

The ServerRegistry uses the Tool Database to maintain synchronized tool metadata across all registered MCP servers.

```mermaid
sequenceDiagram
    participant SR as ServerRegistry
    participant DB as ToolDatabase
    participant MCP as MCP Server
    
    SR->>MCP: List Available Tools
    MCP-->>SR: Tool Metadata Array
    SR->>DB: syncTools(serverName, tools)
    DB->>DB: Begin Transaction
    loop For Each Tool
        DB->>DB: UPSERT Tool
    end
    DB->>DB: Commit Transaction
    DB-->>SR: Sync Complete
    
    Note over SR,DB: On Server Removal
    SR->>DB: removeToolsByServer(serverName)
    DB->>DB: DELETE WHERE server_name
    DB-->>SR: Cleanup Complete
```

The ServerRegistry calls `syncTools()` after successfully connecting to an MCP server to populate the database with available tools. When a server is removed or disconnects, it calls `removeToolsByServer()` to clean up orphaned tool entries.

Sources: [src/application/ServerRegistry.ts](), [src/infrastructure/database/serversToolDatabaseImpl.ts:58-79]()

## Integration with SandboxManager

The SandboxManager queries the Tool Database to route tool execution requests to the appropriate MCP server.

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant SM as SandboxManager
    participant DB as ToolDatabase
    participant SR as ServerRegistry
    participant MCP as MCP Server
    
    Agent->>SM: Execute Tool Request
    SM->>DB: getToolByName(toolName)
    DB-->>SM: ToolInfo with schemas
    
    alt Tool Found
        SM->>SM: Validate Input Against<br/>inputSchema
        SM->>SR: Get Server Client
        SR-->>SM: MCP Client
        SM->>MCP: Execute Tool
        MCP-->>SM: Execution Result
        SM->>SM: Validate Output Against<br/>outputSchema (if present)
        SM-->>Agent: Structured Result
    else Tool Not Found
        SM-->>Agent: Error: Tool Not Found
    end
```

The SandboxManager leverages the database to:
1. Verify tool existence before execution
2. Retrieve input schemas for request validation
3. Retrieve output schemas for response validation
4. Determine which server provides the requested tool

Sources: [src/infrastructure/SandboxManager.ts](), [src/domain/interfaces/IToolDatabase.ts:3-8]()

## Output Schema Preservation

The database preserves optional output schemas to enable response validation and type checking. This feature supports tools that provide structured output definitions beyond simple text responses.

### Schema Storage

Output schemas are stored as serialized JSON strings in the `output_schema` column:

```typescript
const outputSchemaJson = tool.outputSchema ? JSON.stringify(tool.outputSchema) : null;
```

The nullable column design allows tools without output schemas to store `NULL` rather than requiring a default value.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:67]()

### Schema Retrieval

When retrieving tool information, the database conditionally parses output schemas:

```typescript
outputSchema: row.output_schema ? JSON.parse(row.output_schema) : undefined,
```

This ensures that:
- Tools with output schemas receive properly deserialized objects
- Tools without output schemas receive `undefined` (not `null` or an empty object)
- Type safety is maintained through the optional `outputSchema?` field

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:94](), [src/domain/types.ts:7]()

## Tool Synchronization Workflow

The complete tool synchronization workflow involves coordination between multiple components:

```mermaid
graph TD
    A[MCP Server<br/>Connected] --> B[ServerRegistry<br/>Lists Tools]
    B --> C[Receive Tool<br/>Metadata]
    C --> D[Call syncTools]
    D --> E[Database<br/>Transaction]
    E --> F{Existing<br/>Tool?}
    F -->|Yes| G[Update Record<br/>+ Timestamp]
    F -->|No| H[Insert New<br/>Record]
    G --> I[Next Tool]
    H --> I
    I --> J{More<br/>Tools?}
    J -->|Yes| F
    J -->|No| K[Commit<br/>Transaction]
    K --> L[Tools Available<br/>for Agents]
```

### Timestamp Management

Each tool record includes a `last_sync_timestamp` that records when the tool metadata was last synchronized:

```typescript
const timestamp = Date.now();
upsertStmt.run(tool.name, tool.description, serverName, inputSchemaJson, outputSchemaJson, timestamp);
```

This timestamp enables:
- Tracking data freshness
- Implementing cache invalidation strategies
- Debugging synchronization issues
- Future implementation of incremental sync

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:68-69]()

## Performance Considerations

### Synchronous Operations

The database uses better-sqlite3, which provides synchronous operations for predictable performance and simpler error handling:

```typescript
const stmt = this.db.prepare("SELECT * FROM tools WHERE name = ?");
const row = stmt.get(name) as any;
```

Synchronous operations eliminate callback complexity and ensure that database operations complete before proceeding, which is critical for tool routing decisions.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:85-86]()

### Transaction Usage

Bulk synchronization operations use transactions to ensure atomicity and improve performance:

```typescript
const transaction = this.db.transaction((tools: ToolInfo[]) => {
  for (const tool of tools) {
    // ... insert/update operations
  }
});
transaction(tools);
```

Transactions provide:
- **Atomicity**: All tools sync successfully or none do
- **Performance**: Batch commits reduce disk I/O
- **Consistency**: No partial updates if synchronization fails

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:64-73]()

### Prepared Statements

The implementation uses prepared statements for all queries to improve performance and prevent SQL injection:

```typescript
const upsertStmt = this.db.prepare(`
  INSERT OR REPLACE INTO tools (name, description, server_name, input_schema, output_schema, last_sync_timestamp)
  VALUES (?, ?, ?, ?, ?, ?)
`);
```

Prepared statements are compiled once and reused for multiple executions, providing significant performance benefits for batch operations.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:58-61]()

## Error Handling

### Initialization Errors

The singleton implementation requires a database path on first initialization and throws an explicit error if omitted:

```typescript
if (!dbPath) {
  throw new Error("Database path must be provided for first initialization");
}
```

This fail-fast approach prevents silent failures and ensures proper configuration.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:36-38]()

### Query Null Handling

The `getToolByName()` method explicitly handles missing tools by returning `null`:

```typescript
if (!row) return null;
```

This allows calling code to distinguish between "tool not found" and other error conditions, enabling appropriate error responses to AI agents.

Sources: [src/infrastructure/database/serversToolDatabaseImpl.ts:87]()

## Summary

The Tool Metadata Database is a foundational component of the MCP of MCPs architecture, providing persistent, fast, and reliable storage for tool metadata across multiple MCP servers. Its singleton pattern ensures consistency, while its comprehensive schema supports rich tool descriptions including optional output schemas. The database's tight integration with ServerRegistry and SandboxManager enables efficient tool discovery, routing, and execution with proper orphan cleanup and synchronization capabilities. Built on better-sqlite3 with prepared statements and transactions, the database delivers the performance characteristics necessary for real-time AI agent operations while maintaining data integrity through its carefully designed schema and interface contracts.