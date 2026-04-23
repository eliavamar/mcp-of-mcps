# Sandboxed Code Execution

The sandboxed code execution system in `mcp-of-mcps` provides a secure, isolated JavaScript runtime environment that allows AI agents and orchestrators to compose and execute multi-step tool calls across aggregated MCP servers. Rather than exposing raw tool invocation endpoints, the system wraps each downstream tool in a generated module file and runs caller-supplied code inside a VM2-based sandbox — preventing untrusted code from accessing the host process or file system arbitrarily. This capability is exposed to clients as the `run_functions_code` meta-tool and is the primary mechanism through which complex, multi-tool workflows are executed.

---

## Architecture Overview

The sandbox subsystem is composed of three collaborating layers: the **interface contract** (`ISandboxManager`), the **concrete implementation** (`SandboxManagerImpl`), and the **application handler** (`ToolCallHandler`) that bridges MCP tool-call requests to sandbox execution.

```mermaid
graph TD
    A[MCP Client Request] --> B[ToolCallHandler]
    B --> C[ISandboxManager Interface]
    C --> D[SandboxManagerImpl]
    D --> E[NodeVM / vm2]
    D --> F[.sandbox Directory]
    D --> G[serversInfo Mock Module]
    D --> H[toolOutputCache Mock Module]
    E --> I[Generated Tool .cjs Files]
    I --> J[Downstream MCP Client]
    J --> K[Remote MCP Server]
    D --> L[ServersToolDatabaseImpl]
    L --> M[SQLite Database]
```

Sources: [`src/interfaces/ISandboxManager.ts`](../../../src/interfaces/ISandboxManager.ts), [`src/infrastructure/sandbox/SandboxManagerImpl.ts:1-30`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L1-L30), [`src/application/handlers/ToolCallHandler.ts:1-40`](../../../src/application/handlers/ToolCallHandler.ts#L1-L40)

---

## Core Components

### `ISandboxManager` Interface

The public contract for the sandbox subsystem is defined as a TypeScript interface, enabling dependency injection and testability throughout the application.

| Method | Signature | Description |
|---|---|---|
| `initialize` | `(servers: Map<string, ServerInfo>): void` | Bootstraps the sandbox with all known MCP server/tool metadata |
| `execute` | `(code: string): Promise<any>` | Runs arbitrary JavaScript inside the VM and returns the result |

```typescript
export interface ISandboxManager {
  initialize(servers: Map<string, ServerInfo>): void;
  execute(code: string): Promise<any>;
}
```

Sources: [`src/interfaces/ISandboxManager.ts:1-18`](../../../src/interfaces/ISandboxManager.ts#L1-L18)

---

### `SandboxManagerImpl` Class

`SandboxManagerImpl` is the concrete implementation. It manages the VM lifecycle, the on-disk sandbox directory, two in-memory mock modules, and post-execution schema persistence.

#### Key Private State

| Field | Type | Purpose |
|---|---|---|
| `sandboxPath` | `string` | Absolute path to the `.sandbox` directory on disk |
| `vm` | `NodeVM` | The vm2 virtual machine instance |
| `serversInfo` | `Map<string, ServerInfo>` | Frozen read-only map of server metadata injected into the VM |
| `toolOutputCache` | `Map<string, Array<{toolName, output}>>` | Mutable cache collecting tool responses during execution |

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:20-30`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L20-L30)

#### Path Resolution

The constructor resolves the sandbox root relative to the compiled output directory (`build/infrastructure/sandbox`) by traversing three levels up to reach the project root, then appending `.sandbox`. A custom path can be supplied as a constructor argument (absolute or relative to project root).

```typescript
const projectRoot = path.resolve(__dirname, '..', '..', '..');
this.sandboxPath = path.resolve(projectRoot, '.sandbox');
```

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:32-47`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L32-L47)

---

## VM2 Sandbox Configuration

The `NodeVM` instance is configured at construction time with a deliberate set of permissions and restrictions:

```typescript
this.vm = new NodeVM({
  console: 'inherit',
  sandbox: {},
  require: {
    external: true,
    root: this.sandboxPath,
    context: 'sandbox',
    mock: {
      'serversInfo': this.serversInfo,
      'toolOutputCache': this.toolOutputCache,
    },
  },
});
```

| Option | Value | Effect |
|---|---|---|
| `console` | `'inherit'` | Console output from sandbox is forwarded to the host process |
| `sandbox` | `{}` | No additional globals are injected beyond Node built-ins |
| `require.external` | `true` | Allows `require()` of local files within the sandbox root |
| `require.root` | `.sandbox` path | Restricts `require()` resolution to the sandbox directory |
| `require.context` | `'sandbox'` | Modules are loaded in sandbox context so mocks take effect |
| `require.mock['serversInfo']` | `this.serversInfo` | Virtual module exposing frozen server/tool metadata |
| `require.mock['toolOutputCache']` | `this.toolOutputCache` | Virtual module exposing the mutable output cache |

The two mock modules (`serversInfo` and `toolOutputCache`) are the only bridge between the sandboxed code and the host application state. After `initialize()` is called, `serversInfo` is additionally frozen via `this.vm.freeze(...)`, making it read-only from within the VM.

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:49-70`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L49-L70), [`src/infrastructure/sandbox/SandboxManagerImpl.ts:85-90`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L85-L90)

---

## Initialization Flow

When `initialize()` is called (typically at server startup after all MCP connections are established), the sandbox performs the following steps:

```mermaid
sequenceDiagram
    participant App as Application
    participant SM as SandboxManagerImpl
    participant FS as File System
    participant VM as NodeVM

    App->>+SM: initialize(servers)
    SM->>SM: clearAndSetServiceInfoCache(servers)
    SM->>SM: clearAndSetToolOutCache()
    SM->>VM: vm.freeze(serversInfo, 'serversInfo')
    SM->>+FS: mkdirSync(sandboxPath)
    loop For each server
        FS-->>SM: serverFolder created
        loop For each tool
            SM->>SM: generateToolFile(serverName, tool)
            SM->>FS: writeFileSync(tool.title + '.cjs')
        end
    end
    FS-->>-SM: structure ready
    SM-->>-App: initialized
```

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:76-100`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L76-L100), [`src/infrastructure/sandbox/SandboxManagerImpl.ts:143-168`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L143-L168)

### Sandbox Directory Structure

For each registered MCP server and its tools, a corresponding directory and `.cjs` file are created:

```
.sandbox/
├── <serverName>/
│   ├── <tool.title>.cjs
│   └── <tool.title>.cjs
└── <anotherServer>/
    └── <tool.title>.cjs
```

Note that the file is named using `tool.title` (not `tool.name`) and uses the `.cjs` extension to be recognized as CommonJS modules by the vm2 runtime.

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:143-168`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L143-L168)

---

## Generated Tool Files

Each tool is represented as a self-contained CommonJS module file. The `generateToolFile` method produces a wrapper function that:

1. Requires the frozen `serversInfo` mock module to retrieve the live MCP `Client` instance.
2. Calls the downstream MCP server's tool via `client.callTool(...)`.
3. Appends the raw response to the `toolOutputCache` for later schema inference.
4. Returns a normalized, predictable response object to the caller.

```javascript
const serversInfo = require('serversInfo');
const toolOutputCache = require('toolOutputCache');

async function <tool.title>(args) {
    const serverInfo = serversInfo.get("<serverName>");
    if (!serverInfo) throw new Error(`Server <serverName> not exist`);
    if (!serverInfo.client) throw new Error(`Client for server <serverName> not connected`);

    const client = serverInfo.client;
    const response = await client.callTool({
        name: "<tool.name>",
        arguments: args,
    });

    // Append to output cache for schema generation
    const serverCache = toolOutputCache.get("<serverName>");
    if (serverCache) {
        serverCache.push({ toolName: "<tool.name>", output: response });
    }

    return {
        content: response.content || [],
        isError: response.isError || false,
        _meta: { serverName: "<serverName>", toolName: "<tool.name>" }
    };
}

module.exports = <tool.title>;
```

The standardized return shape (`content`, `isError`, `_meta`) ensures that AI agents consuming the results have a consistent structure regardless of which downstream server produced the response.

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:172-220`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L172-L220)

---

## Code Execution Flow

The `execute()` method is the runtime entry point. It runs caller-supplied JavaScript (which typically `require`s one or more generated tool files) inside the VM, awaits any returned Promise, then triggers post-execution side effects.

```mermaid
sequenceDiagram
    participant Handler as ToolCallHandler
    participant SM as SandboxManagerImpl
    participant VM as NodeVM
    participant Tool as Generated .cjs
    participant MCP as Downstream MCP Server
    participant DB as ServersToolDatabaseImpl

    Handler->>+SM: execute(code)
    SM->>+VM: vm.run(code, filename)
    VM->>+Tool: require('<server>/<tool>')
    Tool->>+MCP: client.callTool(...)
    MCP-->>-Tool: response
    Tool->>Tool: push to toolOutputCache
    Tool-->>-VM: normalized result
    VM-->>-SM: result (possibly Promise)
    alt result is Promise
        SM->>SM: await result
    end
    SM->>+DB: updateOutputSchema()
    loop For each cached output
        DB->>DB: convertOutputToSchema(output)
        DB->>DB: getTool(serverName, toolName)
        alt no existing outputSchema
            DB->>DB: updateTool(...)
            SM->>SM: update ServerInfo in-memory
        end
    end
    DB-->>-SM: schemas persisted
    SM->>SM: clearAndSetToolOutCache()
    SM-->>-Handler: finalResult
```

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:103-138`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L103-L138)

### Execution Entry Point

The code is run using a virtual filename within the sandbox path to ensure that relative `require()` calls inside the user-supplied code resolve correctly against the generated tool files:

```typescript
const filename = path.join(this.sandboxPath, 'exec.js');
const result = this.vm.run(code, filename);
```

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:108-110`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L108-L110)

---

## Output Schema Inference

After each execution, `SandboxManagerImpl` inspects the `toolOutputCache` to learn the actual runtime output shape of each tool that was called. This is a key secondary responsibility of the sandbox: progressively enriching the tool registry with inferred output schemas.

The logic is implemented in the private `updateOutputSchema()` method:

1. Iterates over every `(serverName, [{toolName, output}])` entry in the cache.
2. Calls `convertOutputToSchema(output)` from `src/utils.ts`, which uses the `to-json-schema` library to derive a JSON Schema from the live response object.
3. Fetches the corresponding `StoredTool` from `ServersToolDatabaseImpl`.
4. If the tool does **not** already have an `originalOutputSchema`, it persists the inferred schema and updates the in-memory `ServerInfo` entry.

```typescript
const outputSchema = convertOutputToSchema(output);
// ...
await toolDatabase.updateTool(
  serverName,
  toolName,
  JSON.stringify(outputSchema),
  false  // originalOutputSchema = false (inferred, not declared)
);
```

The `originalOutputSchema: false` flag distinguishes inferred schemas from schemas declared by the MCP server itself, allowing the system to avoid overwriting authoritative schemas.

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:140-195`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L140-L195), [`src/utils.ts:1-20`](../../../src/utils.ts#L1-L20), [`src/infrastructure/database/serversToolDatabaseImpl.ts:155-185`](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L155-L185)

### `convertOutputToSchema` Utility

```typescript
export function convertOutputToSchema(output: any): Tool["outputSchema"] | undefined {
  const schema = toJsonSchema(output);
  return schema as Tool["outputSchema"];
}
```

This utility wraps the `to-json-schema` package to produce a JSON Schema compatible with the MCP SDK's `Tool["outputSchema"]` type.

Sources: [`src/utils.ts:14-19`](../../../src/utils.ts#L14-L19)

---

## Integration with `ToolCallHandler`

The `ToolCallHandler` is the application-layer class that receives MCP tool-call requests and routes them to the appropriate subsystem. For the `run_functions_code` meta-tool, it delegates entirely to `ISandboxManager.execute()`:

```typescript
async handleRunCode(args: RunCodeArgs): Promise<ToolResponse> {
  const { code } = args;
  if (typeof code !== "string") {
    return { content: [{ type: "text", text: "Error: code must be a string" }] };
  }
  try {
    const result = await this.sandboxManager.execute(code);
    const content = JSON.stringify(result, null, 2);
    return { content: [{ type: "text", text: content }] };
  } catch (error) {
    return this.formatError(error as Error);
  }
}
```

The handler performs only minimal validation (type-check on `code`) and wraps the result or error in the MCP `CallToolResult` format before returning it to the client.

Sources: [`src/application/handlers/ToolCallHandler.ts:107-130`](../../../src/application/handlers/ToolCallHandler.ts#L107-L130)

The `ToolCallHandler` receives the sandbox manager via constructor injection, keeping it decoupled from the concrete implementation:

```typescript
constructor(
  private serverRegistry: IServerRegistry,
  private toolsParser: IToolsParser,
  private sandboxManager: ISandboxManager,
  private vectorStore: IVectorStore
) {}
```

Sources: [`src/application/handlers/ToolCallHandler.ts:48-54`](../../../src/application/handlers/ToolCallHandler.ts#L48-L54)

---

## Database Persistence Layer

The `ServersToolDatabaseImpl` singleton provides the SQLite-backed persistence for inferred output schemas. Its schema is minimal by design — it stores only what cannot be reliably re-derived from the live MCP servers at startup.

### `tools` Table Schema

| Column | Type | Constraint | Description |
|---|---|---|---|
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Internal row identifier |
| `serverName` | `TEXT` | `NOT NULL` | Name of the originating MCP server |
| `toolName` | `TEXT` | `NOT NULL` | Original tool name from the server |
| `outputSchema` | `TEXT` | nullable | JSON-serialized JSON Schema of tool output |
| `originalOutputSchema` | `INTEGER` | `NOT NULL` | `1` if declared by server, `0` if inferred |
| `lastUpdated` | `INTEGER` | `NOT NULL` | Unix timestamp of last update |

The `(serverName, toolName)` pair is enforced as `UNIQUE`, and an index on `serverName` accelerates per-server lookups.

Sources: [`src/infrastructure/database/serversToolDatabaseImpl.ts:85-105`](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L85-L105)

The database is accessed via the singleton pattern:

```typescript
const toolDatabase = ServersToolDatabaseImpl.getInstance();
```

Sources: [`src/infrastructure/database/serversToolDatabaseImpl.ts:55-60`](../../../src/infrastructure/database/serversToolDatabaseImpl.ts#L55-L60), [`src/infrastructure/sandbox/SandboxManagerImpl.ts:141`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L141)

---

## Cache Management

The `toolOutputCache` is reset before and after each execution cycle to prevent stale data from leaking between calls. Two methods manage this lifecycle:

| Method | Behavior |
|---|---|
| `clearAndSetToolOutCache()` | Clears the map and re-initializes an empty array for every known server |
| `clearServerCache(serverName)` | Truncates the array for a single server without removing the key |
| `getServerOutputs(serverName)` | Returns the cached outputs for a specific server |
| `getAllOutputs()` | Returns the entire cache map |

```typescript
clearAndSetToolOutCache(): void {
  this.toolOutputCache.clear();
  for (const [serverName] of this.serversInfo) {
    this.toolOutputCache.set(serverName, []);
  }
}
```

Sources: [`src/infrastructure/sandbox/SandboxManagerImpl.ts:240-280`](../../../src/infrastructure/sandbox/SandboxManagerImpl.ts#L240-L280)

---

## Domain Types

The sandbox system relies on the `ServerInfo` type as its primary data contract:

```typescript
export interface ServerInfo {
  name: string;
  client: Client;   // Live MCP SDK Client instance
  tools: Tool[];    // Tool definitions from the server
}
```

The `client` field is the live `@modelcontextprotocol/sdk` `Client` instance. Generated tool files access this via the frozen `serversInfo` mock module to make actual RPC calls to downstream servers.

Sources: [`src/domain/types.ts:14-19`](../../../src/domain/types.ts#L14-L19)

---

## Summary

The sandboxed code execution system is a central capability of `mcp-of-mcps`. It uses vm2's `NodeVM` to run AI-supplied JavaScript in an isolated environment where the only available external interfaces are the generated tool wrapper modules — each of which calls a specific downstream MCP server's tool through its live SDK client. The sandbox is initialized by generating a `.cjs` file per tool under a controlled `.sandbox` directory, and two virtual mock modules (`serversInfo` and `toolOutputCache`) bridge host state into the VM safely. After each execution, the system infers JSON Schemas from observed tool outputs and persists them to SQLite via `ServersToolDatabaseImpl`, progressively enriching the tool registry without overwriting server-declared schemas. The entire subsystem is wired into the application via dependency injection through the `ISandboxManager` interface, keeping the concrete implementation swappable and independently testable.