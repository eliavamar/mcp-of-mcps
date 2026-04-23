# Configuration Loading and Application Bootstrap

The `mcp-of-mcps` project uses a clean, layered bootstrap sequence to transform raw configuration into a fully operational meta-MCP server. Two dedicated modules — `ConfigLoader` and `AppFactory` — handle this responsibility: `ConfigLoader` resolves server configuration from multiple input sources, while `AppFactory` wires every infrastructure, application, and presentation component together using manual dependency injection. The entry point (`src/index.ts`) orchestrates these two steps before handing control to the running server.

---

## Overview of the Bootstrap Flow

The entire startup sequence is initiated from `src/index.ts` in three lines of logic:

1. Load configuration via `ConfigLoader.loadConfig()`.
2. Construct the fully-wired application via `AppFactory.createMcpServer(config)`.
3. Call `mcpServer.start()` to initialize connections, index tools, and begin listening.

```typescript
// src/index.ts
const config = ConfigLoader.loadConfig();
const mcpServer = AppFactory.createMcpServer(config);
mcpServer.start().catch((error: Error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

Sources: [src/index.ts:1-12](../../../src/index.ts#L1-L12)

The diagram below illustrates the end-to-end bootstrap flow:

```mermaid
graph TD
    A[index.ts Entry Point] --> B[ConfigLoader.loadConfig]
    B --> C{Config Source?}
    C --> D[MCP_SERVERS_CONFIG\nEnv Variable]
    C --> E[--config\nCLI Argument]
    C --> F[--config-file\nFile Path]
    D --> G[Parsed Config Array]
    E --> G
    F --> G
    G --> H[AppFactory.createMcpServer]
    H --> I[Infrastructure Layer]
    H --> J[Application Layer]
    H --> K[Presentation Layer]
    I --> L[McpOfMcps Instance]
    J --> L
    K --> L
    L --> M[mcpServer.start]
    M --> N[DB Initialize]
    N --> O[Register Servers]
    O --> P[Index Vector Store]
    P --> Q[Init Sandbox]
    Q --> R[StdioTransport Connect]
```

Sources: [src/index.ts:1-12](../../../src/index.ts#L1-L12), [src/config/ConfigLoader.ts:1-56](../../../src/config/ConfigLoader.ts#L1-L56), [src/config/AppFactory.ts:1-50](../../../src/config/AppFactory.ts#L1-L50), [src/presentation/McpOfMcps.ts:100-135](../../../src/presentation/McpOfMcps.ts#L100-L135)

---

## Configuration Loading (`ConfigLoader`)

### Responsibility

`ConfigLoader` is a static utility class in `src/config/ConfigLoader.ts`. Its sole public method, `loadConfig()`, resolves an array of `McpServerConnectionConfig` objects by probing three input sources in a defined priority order. If none of the sources provides a valid configuration, the process exits with an error message.

Sources: [src/config/ConfigLoader.ts:1-56](../../../src/config/ConfigLoader.ts#L1-L56)

### Priority Order and Input Sources

The three configuration sources are evaluated in the following order:

| Priority | Source | Mechanism | Format |
|----------|--------|-----------|--------|
| 1 | `MCP_SERVERS_CONFIG` environment variable | `process.env.MCP_SERVERS_CONFIG` | JSON string |
| 2 | `--config` CLI argument | `process.argv` inline value | JSON string |
| 3 | `--config-file` CLI argument | File path read via `fs.readFileSync` | JSON file |

Sources: [src/config/ConfigLoader.ts:10-45](../../../src/config/ConfigLoader.ts#L10-L45)

#### Source 1 — Environment Variable

```typescript
if (process.env.MCP_SERVERS_CONFIG) {
  try {
    return JSON.parse(process.env.MCP_SERVERS_CONFIG);
  } catch (error) {
    console.error("Error parsing MCP_SERVERS_CONFIG:", error);
    process.exit(1);
  }
}
```

Sources: [src/config/ConfigLoader.ts:10-17](../../../src/config/ConfigLoader.ts#L10-L17)

#### Source 2 — Inline CLI JSON

```typescript
const configIndex = process.argv.indexOf("--config");
if (configIndex !== -1 && process.argv[configIndex + 1]) {
  try {
    return JSON.parse(process.argv[configIndex + 1]);
  } catch (error) { ... }
}
```

Sources: [src/config/ConfigLoader.ts:19-27](../../../src/config/ConfigLoader.ts#L19-L27)

#### Source 3 — Config File Path

```typescript
const configFileIndex = process.argv.indexOf("--config-file");
if (configFileIndex !== -1 && process.argv[configFileIndex + 1]) {
  try {
    const configFile = process.argv[configFileIndex + 1];
    const fileContent = fs.readFileSync(configFile, "utf-8");
    return JSON.parse(fileContent);
  } catch (error) { ... }
}
```

Sources: [src/config/ConfigLoader.ts:29-39](../../../src/config/ConfigLoader.ts#L29-L39)

### Error Handling

If all three sources are exhausted without a valid configuration, `ConfigLoader` prints usage instructions to `stderr` and calls `process.exit(1)`. Parse errors at any source also trigger an immediate `process.exit(1)` after logging the error.

```
No configuration provided. Use one of:
  - Environment variable: MCP_SERVERS_CONFIG
  - Command line: --config '<json>'
  - Config file: --config-file <path>
```

Sources: [src/config/ConfigLoader.ts:41-55](../../../src/config/ConfigLoader.ts#L41-L55)

### Configuration Resolution Flow

```mermaid
graph TD
    A[loadConfig Called] --> B{MCP_SERVERS_CONFIG\nset?}
    B --> |Yes| C[Parse JSON\nfrom env]
    C --> D{Parse OK?}
    D --> |Yes| E[Return Config]
    D --> |No| F[Log Error\nprocess.exit 1]
    B --> |No| G{--config\narg present?}
    G --> |Yes| H[Parse inline\nJSON string]
    H --> I{Parse OK?}
    I --> |Yes| E
    I --> |No| F
    G --> |No| J{--config-file\narg present?}
    J --> |Yes| K[Read file\nParse JSON]
    K --> L{Read+Parse OK?}
    L --> |Yes| E
    L --> |No| F
    J --> |No| M[Print usage\nprocess.exit 1]
```

Sources: [src/config/ConfigLoader.ts:8-55](../../../src/config/ConfigLoader.ts#L8-L55)

---

## Application Factory (`AppFactory`)

### Responsibility

`AppFactory` in `src/config/AppFactory.ts` implements the Factory pattern with manual dependency injection. It instantiates all layers of the application — infrastructure, application services, and presentation — and wires them together before returning a ready-to-start `McpOfMcps` instance. No IoC container or decorator-based injection is used.

Sources: [src/config/AppFactory.ts:1-50](../../../src/config/AppFactory.ts#L1-L50)

### Component Layers

The factory constructs components in strict bottom-up layer order:

#### Infrastructure Layer

| Component | Class | Constructor Arguments | Purpose |
|-----------|-------|-----------------------|---------|
| `connectionManager` | `ConnectionManager` | _(none)_ | Manages transport connections to child MCP servers |
| `embeddingsManager` | `EmbeddingsManager` | _(none)_ | Generates vector embeddings for tools |
| `vectorStore` | `VectorStoreImpl` | `embeddingsManager`, `'.vector-index'` | Persists and queries tool embeddings |
| `sandboxManager` | `SandboxManagerImpl` | `'.sandbox'` | Provides sandboxed code execution |
| `toolDatabase` | `ServersToolDatabaseImpl.getInstance()` | _(singleton)_ | SQLite-backed tool metadata store |

Sources: [src/config/AppFactory.ts:21-27](../../../src/config/AppFactory.ts#L21-L27)

#### Application Layer

| Component | Class | Dependencies |
|-----------|-------|--------------|
| `serverRegistry` | `ServerRegistryService` | `connectionManager`, `toolDatabase` |
| `toolsParser` | `ToolsParserService` | _(none)_ |
| `toolCallHandler` | `ToolCallHandler` | `serverRegistry`, `toolsParser`, `sandboxManager`, `vectorStore` |

Sources: [src/config/AppFactory.ts:29-36](../../../src/config/AppFactory.ts#L29-L36)

#### Presentation Layer

The fully constructed `McpOfMcps` instance receives all components via its constructor:

```typescript
return new McpOfMcps(
  config,
  toolCallHandler,
  serverRegistry,
  vectorStore,
  sandboxManager,
  toolsParser,
  toolDatabase
);
```

Sources: [src/config/AppFactory.ts:38-47](../../../src/config/AppFactory.ts#L38-L47)

### Dependency Graph

```mermaid
graph TD
    CFG[Config Array] --> MCPS[McpOfMcps]
    TCH[ToolCallHandler] --> MCPS
    SR[ServerRegistry\nService] --> MCPS
    VS[VectorStoreImpl] --> MCPS
    SM[SandboxManager\nImpl] --> MCPS
    TP[ToolsParser\nService] --> MCPS
    TDB[ServersToolDatabase\nImpl] --> MCPS

    CM[ConnectionManager] --> SR
    TDB --> SR

    SR --> TCH
    TP --> TCH
    SM --> TCH
    VS --> TCH

    EM[EmbeddingsManager] --> VS
```

Sources: [src/config/AppFactory.ts:19-47](../../../src/config/AppFactory.ts#L19-L47)

---

## Server Initialization (`McpOfMcps.start`)

Once `AppFactory.createMcpServer` returns the `McpOfMcps` instance, `start()` is called. This method performs a sequential initialization of all runtime components before connecting the stdio transport.

Sources: [src/presentation/McpOfMcps.ts:118-135](../../../src/presentation/McpOfMcps.ts#L118-L135)

### Initialization Sequence

```mermaid
sequenceDiagram
    participant idx as index.ts
    participant mcp as McpOfMcps
    participant db as ToolDatabase
    participant reg as ServerRegistry
    participant vs as VectorStore
    participant sb as SandboxManager
    participant tr as StdioTransport

    idx ->>+ mcp: start()
    mcp ->>+ db: initialize()
    db -->>- mcp: ready
    mcp ->>+ reg: createConnections(config)
    reg -->>- mcp: connections established
    mcp ->>+ reg: registerAllServers()
    reg -->>- mcp: servers registered
    mcp ->>+ vs: initialize()
    vs -->>- mcp: ready
    mcp ->>+ vs: indexTools(allServers)
    vs -->>- mcp: tools indexed
    mcp ->>+ sb: initialize(allServers)
    sb -->>- mcp: sandbox ready
    mcp ->>+ tr: new StdioServerTransport()
    mcp ->>+ mcp: mcpServer.connect(transport)
    mcp -->>- idx: listening
```

Sources: [src/presentation/McpOfMcps.ts:100-135](../../../src/presentation/McpOfMcps.ts#L100-L135)

### Initialization Steps Detail

| Step | Method Called | Description |
|------|--------------|-------------|
| 1 | `toolDatabase.initialize()` | Sets up SQLite schema before any tool data is written |
| 2 | `serverRegistry.createConnections(config)` | Opens transport connections to all configured child MCP servers |
| 3 | `serverRegistry.registerAllServers()` | Discovers tools from each connected server and syncs them to the database |
| 4 | `vectorStore.initialize()` | Loads or creates the vector index at `.vector-index` |
| 5 | `vectorStore.indexTools(allServers)` | Embeds and stores all tool descriptions for semantic search |
| 6 | `sandboxManager.initialize(allServers)` | Prepares the sandboxed execution environment at `.sandbox` |
| 7 | `mcpServer.connect(transport)` | Attaches `StdioServerTransport` and begins accepting MCP protocol messages |

Sources: [src/presentation/McpOfMcps.ts:107-132](../../../src/presentation/McpOfMcps.ts#L107-L132)

### MCP Server Identity

The underlying `McpServer` instance is created in the `McpOfMcps` constructor with the following identity metadata:

```typescript
this.mcpServer = new McpServer(
  {
    name: "mcp-of-mcps",
    version: "1.0.0",
  },
  {
    capabilities: { tools: {} },
    instructions: ""
  }
);
```

Sources: [src/presentation/McpOfMcps.ts:57-68](../../../src/presentation/McpOfMcps.ts#L57-L68)

---

## Build and Runtime Configuration

### TypeScript Compilation

The project is compiled with TypeScript targeting `ES2022` with Node16 module resolution, producing output in the `./build` directory.

| `tsconfig.json` Option | Value | Effect |
|------------------------|-------|--------|
| `target` | `ES2022` | Enables modern JS features |
| `module` | `Node16` | Native ESM with `.js` extension imports |
| `moduleResolution` | `Node16` | Resolves ESM-style imports correctly |
| `outDir` | `./build` | Compiled output location |
| `rootDir` | `./src` | Source root |
| `strict` | `true` | Full TypeScript strict mode |

Sources: [tsconfig.json:1-17](../../../tsconfig.json#L1-L17)

### Package Entry Points

The `package.json` defines both a programmatic entry and a CLI binary:

```json
"main": "index.js",
"bin": {
  "mcp-of-mcps": "./build/index.js"
}
```

The `build` script compiles TypeScript and marks the entry point executable:

```json
"build": "tsc && chmod 755 build/index.js"
```

Sources: [package.json:4-13](../../../package.json#L4-L13)

### Runtime Dependencies Relevant to Bootstrap

| Package | Version | Role in Bootstrap |
|---------|---------|-------------------|
| `@modelcontextprotocol/sdk` | `^1.21.1` | Provides `McpServer` and `StdioServerTransport` |
| `@xenova/transformers` | `^2.6.0` | Powers `EmbeddingsManager` for vector indexing |
| `better-sqlite3` | `^12.4.5` | Backs `ServersToolDatabaseImpl` |
| `vectra` | `^0.9.0` | Backs `VectorStoreImpl` with local vector index |
| `vm2` | `3.10.0` | Powers `SandboxManagerImpl` |

Sources: [package.json:20-30](../../../package.json#L20-L30)

---

## Summary

The bootstrap sequence of `mcp-of-mcps` is deliberately simple and linear. `ConfigLoader` resolves `McpServerConnectionConfig[]` from one of three prioritized sources (environment variable, inline CLI JSON, or a JSON file path), failing fast with clear usage guidance if none is available. `AppFactory` then constructs every layer of the application — infrastructure, services, and presentation — through explicit constructor injection, keeping all dependencies visible and testable. Finally, `McpOfMcps.start()` performs an ordered async initialization of the database, server registry, vector store, and sandbox before connecting the stdio transport and beginning to serve MCP protocol requests. This design ensures that all subsystems are fully ready before the server accepts any incoming tool calls.