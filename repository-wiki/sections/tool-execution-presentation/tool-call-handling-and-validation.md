# Tool Call Handling and Validation

The tool call handling and validation subsystem is the core request-processing layer of `mcp-of-mcps`. It sits between the MCP protocol presentation layer and the underlying application services, ensuring that every incoming tool invocation is structurally valid before any business logic executes, and that results are formatted consistently for the MCP SDK. The system is organized around two focused classes — `ArgsValidator` and `ToolCallHandler` — coordinated by the `McpOfMcps` presentation layer, which routes requests from the MCP server to the appropriate handler.

---

## Architecture Overview

The tool call pipeline follows a strict layered architecture: the `McpOfMcps` presentation class receives raw MCP protocol requests, delegates argument validation to `ArgsValidator`, then forwards validated, typed arguments to `ToolCallHandler`. Each handler method interacts with one or more injected infrastructure services (`IServerRegistry`, `IToolsParser`, `ISandboxManager`, `IVectorStore`) and returns a `ToolResponse` (aliased from the MCP SDK's `CallToolResult`) back through the chain.

```mermaid
graph TD
    A[MCP Client Request] --> B[McpOfMcps\nRequest Handler]
    B --> C{Tool Name\nRouter}
    C --> D[ArgsValidator\nvalidate*]
    D --> E{Validation\nResult}
    E -->|failure| F[Error Response\nto Client]
    E -->|success| G[ToolCallHandler\nhandle*]
    G --> H[IServerRegistry]
    G --> I[IToolsParser]
    G --> J[ISandboxManager]
    G --> K[IVectorStore]
    H --> L[ToolResponse]
    I --> L
    J --> L
    K --> L
    L --> M[MCP Client\nResponse]
```

Sources: [src/presentation/McpOfMcps.ts:1-50](../../../src/presentation/McpOfMcps.ts#L1-L50), [src/application/handlers/ToolCallHandler.ts:1-50](../../../src/application/handlers/ToolCallHandler.ts#L1-L50), [src/application/validators/ArgsValidator.ts:1-20](../../../src/application/validators/ArgsValidator.ts#L1-L20)

---

## Exposed Tools

The meta-server exposes four tools to MCP clients. Three are statically defined; one (`get_mcps_servers_overview`) is generated dynamically at request time to embed the current server landscape.

| Tool Name | Purpose | Requires Args |
|---|---|---|
| `get_mcps_servers_overview` | Discover all connected servers and their tools | No |
| `get_tools_overview` | Get detailed schemas and usage examples for specific tools | Yes — `toolPaths` |
| `semantic_search_tools` | Find tools via natural language similarity search | Yes — `query`, optional `limit` |
| `run_functions_code` | Execute JavaScript code that composes multiple tool calls | Yes — `code` |

Sources: [src/presentation/prompts/PromptDefinitions.ts:27-200](../../../src/presentation/prompts/PromptDefinitions.ts#L27-L200), [src/presentation/McpOfMcps.ts:83-130](../../../src/presentation/McpOfMcps.ts#L83-L130)

The static definitions (`TOOL_DEFINITIONS`) and the dynamic generator (`getServersOverviewToolDefinition`) are co-located in `PromptDefinitions.ts` and merged at `ListTools` request time:

```typescript
const serversOverViewTool: Tool = getServersOverviewToolDefinition(
  this.toolsParser.getServersOverview(this.serverRegistry.getAllServers())
);
const tools = [...TOOL_DEFINITIONS, serversOverViewTool];
return { tools: tools };
```

Sources: [src/presentation/McpOfMcps.ts:84-89](../../../src/presentation/McpOfMcps.ts#L84-L89)

---

## Request Routing

Incoming `CallToolRequest` messages are handled by a `switch` statement inside `McpOfMcps.setupHandlers`. Each `case` follows an identical three-step pattern:

1. **Validate** arguments using the appropriate `ArgsValidator` static method.
2. **Short-circuit** with an error response if validation fails.
3. **Delegate** to the matching `ToolCallHandler` method with the typed, validated data.

```typescript
case "get_tools_overview": {
  const validation = ArgsValidator.validateGetToolsOverview(args);
  if (!validation.success) {
    return {
      content: [{ type: "text", text: `Error: ${validation.error}` }]
    };
  }
  return await this.toolCallHandler.handleGetToolsOverview(validation.data!);
}
```

Sources: [src/presentation/McpOfMcps.ts:93-130](../../../src/presentation/McpOfMcps.ts#L93-L130)

The `default` case returns a `Tool '${name}' not found` error response, ensuring unknown tool names are handled gracefully rather than throwing exceptions.

Sources: [src/presentation/McpOfMcps.ts:131-137](../../../src/presentation/McpOfMcps.ts#L131-L137)

---

## Argument Validation (`ArgsValidator`)

`ArgsValidator` provides three static methods, one per parameterized tool. Each method accepts `Record<string, unknown> | undefined` and returns a `ValidationResult<T>` discriminated union.

Sources: [src/application/validators/ArgsValidator.ts](../../../src/application/validators/ArgsValidator.ts)

### `ValidationResult<T>` Type

```typescript
export interface ValidationResult<T> {
  success: boolean;
  data?: T;
  error?: string;
}
```

When `success` is `true`, `data` is guaranteed to be populated with a typed argument object. When `success` is `false`, `error` contains a human-readable message suitable for returning directly to the client.

Sources: [src/application/validators/ArgsValidator.ts:4-9](../../../src/application/validators/ArgsValidator.ts#L4-L9)

### Validation Rules by Tool

#### `validateGetToolsOverview`

| Check | Error Message |
|---|---|
| `args` is `undefined` | `"Arguments are required for get_tools_overview"` |
| `toolPaths` is missing | `"toolPaths is required"` |
| `toolPaths` is not an array | `"toolPaths must be an array"` |
| Any element is not a string | `"toolPaths must be an array of strings"` |

Sources: [src/application/validators/ArgsValidator.ts:32-64](../../../src/application/validators/ArgsValidator.ts#L32-L64)

#### `validateSemanticSearch`

| Check | Error Message |
|---|---|
| `args` is `undefined` | `"Arguments are required for semantic_search_tools"` |
| `query` is missing/falsy | `"query is required"` |
| `query` is not a string | `"query must be a string"` |
| `limit` is present but not a number | `"limit must be a number"` |

Sources: [src/application/validators/ArgsValidator.ts:69-101](../../../src/application/validators/ArgsValidator.ts#L69-L101)

#### `validateRunCode`

| Check | Error Message |
|---|---|
| `args` is `undefined` | `"Arguments are required for run_functions_code"` |
| `code` is missing/falsy | `"code is required"` |
| `code` is not a string | `"code must be a string"` |

Sources: [src/application/validators/ArgsValidator.ts:106-128](../../../src/application/validators/ArgsValidator.ts#L106-L128)

### Validation Flow

```mermaid
graph TD
    A[Raw args\nRecord or undefined] --> B{args defined?}
    B -->|No| Z[Return failure\nwith error string]
    B -->|Yes| C{Required field\npresent?}
    C -->|No| Z
    C -->|Yes| D{Correct\ntype?}
    D -->|No| Z
    D -->|Yes| E{Optional fields\nvalid if present?}
    E -->|No| Z
    E -->|Yes| F[Return success\nwith typed data]
```

Sources: [src/application/validators/ArgsValidator.ts:32-128](../../../src/application/validators/ArgsValidator.ts#L32-L128)

---

## Tool Call Handlers (`ToolCallHandler`)

`ToolCallHandler` is instantiated with four injected dependencies and exposes one public method per tool. All methods return `Promise<ToolResponse>` where `ToolResponse` is a direct alias for the MCP SDK's `CallToolResult`.

Sources: [src/application/handlers/ToolCallHandler.ts:36-55](../../../src/application/handlers/ToolCallHandler.ts#L36-L55)

### Constructor and Dependencies

```typescript
export class ToolCallHandler {
  constructor(
    private serverRegistry: IServerRegistry,
    private toolsParser: IToolsParser,
    private sandboxManager: ISandboxManager,
    private vectorStore: IVectorStore
  ) {}
}
```

Sources: [src/application/handlers/ToolCallHandler.ts:40-55](../../../src/application/handlers/ToolCallHandler.ts#L40-L55)

| Dependency | Interface | Used By |
|---|---|---|
| `serverRegistry` | `IServerRegistry` | `handleGetServersOverview`, `handleGetToolsOverview` |
| `toolsParser` | `IToolsParser` | `handleGetServersOverview`, `handleGetToolsOverview` |
| `sandboxManager` | `ISandboxManager` | `handleRunCode` |
| `vectorStore` | `IVectorStore` | `handleSemanticSearch` |

Sources: [src/application/handlers/ToolCallHandler.ts:1-10](../../../src/application/handlers/ToolCallHandler.ts#L1-L10), [src/interfaces/IToolsParser.ts](../../../src/interfaces/IToolsParser.ts)

### `handleGetServersOverview`

Calls `toolsParser.getServersOverview(serverRegistry.getAllServers())` and wraps the resulting string in a single `text` content item. This handler takes no arguments and cannot fail at the application level.

Sources: [src/application/handlers/ToolCallHandler.ts:58-69](../../../src/application/handlers/ToolCallHandler.ts#L58-L69)

### `handleGetToolsOverview`

Delegates to `toolsParser.getToolsOverview(servers, toolPaths)`. The `ToolsParserService` implementation validates path format (`serverName/toolName`) and throws on unknown servers or tools; the handler catches these and routes them through `formatError`.

Sources: [src/application/handlers/ToolCallHandler.ts:74-93](../../../src/application/handlers/ToolCallHandler.ts#L74-L93), [src/application/services/ToolsParserService.ts:47-80](../../../src/application/services/ToolsParserService.ts#L47-L80)

### `handleSemanticSearch`

Performs a secondary runtime type-check on `query` (in addition to `ArgsValidator`), then calls `vectorStore.search(query, limit)` with a default `limit` of `5`. Results are mapped to a presentation-friendly shape before serialization:

```typescript
const formattedResults = results.map(r => ({
  serverName: r.serverName,
  toolName: r.toolName,
  description: r.description,
  similarityScore: r.score.toFixed(3),
  fullPath: `${r.serverName}/${r.toolName}`
}));
```

Sources: [src/application/handlers/ToolCallHandler.ts:98-127](../../../src/application/handlers/ToolCallHandler.ts#L98-L127)

### `handleRunCode`

Performs a secondary runtime type-check on `code`, then delegates to `sandboxManager.execute(code)`. The sandbox returns a parsed data structure that is serialized with `JSON.stringify(result, null, 2)` for output.

Sources: [src/application/handlers/ToolCallHandler.ts:132-155](../../../src/application/handlers/ToolCallHandler.ts#L132-L155)

### `formatError` (Private)

All `try/catch` blocks within handler methods delegate to this private utility, which normalizes any `Error` into a consistent `ToolResponse`:

```typescript
private formatError(error: Error): ToolResponse {
  const errorMessage = error.message || String(error);
  return {
    content: [{ type: "text", text: `Error: ${errorMessage}` }],
  };
}
```

Sources: [src/application/handlers/ToolCallHandler.ts:160-168](../../../src/application/handlers/ToolCallHandler.ts#L160-L168)

---

## End-to-End Request Sequence

The following sequence diagram illustrates a `run_functions_code` request through the full stack:

```mermaid
sequenceDiagram
    participant C as MCP Client
    participant M as McpOfMcps
    participant V as ArgsValidator
    participant H as ToolCallHandler
    participant S as ISandboxManager

    C ->> M: CallToolRequest\n(run_functions_code)
    activate M
    M ->> V: validateRunCode(args)
    activate V
    V -->> M: ValidationResult<RunCodeArgs>
    deactivate V
    alt validation failure
        M -->> C: Error content response
    else validation success
        M ->> H: handleRunCode(data)
        activate H
        H ->> S: execute(code)
        activate S
        S -->> H: result object
        deactivate S
        H -->> M: ToolResponse
        deactivate H
        M -->> C: ToolResponse
    end
    deactivate M
```

Sources: [src/presentation/McpOfMcps.ts:116-128](../../../src/presentation/McpOfMcps.ts#L116-L128), [src/application/handlers/ToolCallHandler.ts:132-155](../../../src/application/handlers/ToolCallHandler.ts#L132-L155), [src/application/validators/ArgsValidator.ts:106-128](../../../src/application/validators/ArgsValidator.ts#L106-L128)

---

## `ToolsParserService` — Tool Metadata Formatting

`ToolsParserService` implements `IToolsParser` and is responsible for generating the human- and LLM-readable strings returned by the discovery and introspection handlers.

Sources: [src/application/services/ToolsParserService.ts](../../../src/application/services/ToolsParserService.ts), [src/interfaces/IToolsParser.ts](../../../src/interfaces/IToolsParser.ts)

### `getServersOverview`

Iterates all servers, optionally prepends server instructions, then appends each tool as a `serverName/toolName` line. Lines are sorted alphabetically before joining. A static guidance note (`SERVERS_OVERVIEW_ADDITIONAL_ANS`) is appended to direct the LLM to use `get_tools_overview` next.

Sources: [src/application/services/ToolsParserService.ts:22-44](../../../src/application/services/ToolsParserService.ts#L22-L44)

### `getToolsOverview`

For each path in `toolPaths`:
1. Splits on `/` — throws if the result is not exactly two parts.
2. Looks up the server in the registry — throws if not found.
3. Finds the tool by `title` — logs an error (but does not throw) if the tool is absent.
4. Augments the tool object with a `exampleUsage` code snippet and a `name` alias.

The final array is JSON-serialized and suffixed with `TOOLS_OVERVIEW_ADDITIONAL_ANS`, which guides the LLM toward `run_functions_code`.

Sources: [src/application/services/ToolsParserService.ts:47-80](../../../src/application/services/ToolsParserService.ts#L47-L80)

---

## Response Format

All responses — success and error — conform to the MCP SDK `CallToolResult` structure. The meta-server exclusively uses the `text` content type.

```typescript
// Success shape
{
  content: [{ type: "text", text: "<string payload>" }]
}

// Error shape (from formatError or inline validation)
{
  content: [{ type: "text", text: "Error: <message>" }]
}
```

Sources: [src/application/handlers/ToolCallHandler.ts:13-15](../../../src/application/handlers/ToolCallHandler.ts#L13-L15), [src/application/handlers/ToolCallHandler.ts:160-168](../../../src/application/handlers/ToolCallHandler.ts#L160-L168)

---

## Class Relationships

```mermaid
classDiagram
    class McpOfMcps {
        -toolCallHandler: ToolCallHandler
        -serverRegistry: IServerRegistry
        -vectorStore: IVectorStore
        -sandboxManager: ISandboxManager
        -toolsParser: IToolsParser
        +setupHandlers()
        +start()
    }
    class ToolCallHandler {
        -serverRegistry: IServerRegistry
        -toolsParser: IToolsParser
        -sandboxManager: ISandboxManager
        -vectorStore: IVectorStore
        +handleGetServersOverview()
        +handleGetToolsOverview()
        +handleSemanticSearch()
        +handleRunCode()
        -formatError()
    }
    class ArgsValidator {
        +validateGetToolsOverview()
        +validateSemanticSearch()
        +validateRunCode()
    }
    class ToolsParserService {
        +getServersOverview()
        +getToolsOverview()
    }
    class IToolsParser {
        <<interface>>
        +getServersOverview()
        +getToolsOverview()
    }
    McpOfMcps --> ToolCallHandler : delegates to
    McpOfMcps --> ArgsValidator : validates with
    ToolCallHandler --> IToolsParser : uses
    ToolsParserService ..|> IToolsParser : implements
```

Sources: [src/presentation/McpOfMcps.ts:1-145](../../../src/presentation/McpOfMcps.ts#L1-L145), [src/application/handlers/ToolCallHandler.ts:36-170](../../../src/application/handlers/ToolCallHandler.ts#L36-L170), [src/application/validators/ArgsValidator.ts:1-130](../../../src/application/validators/ArgsValidator.ts#L1-L130), [src/interfaces/IToolsParser.ts](../../../src/interfaces/IToolsParser.ts), [src/application/services/ToolsParserService.ts](../../../src/application/services/ToolsParserService.ts)

---

## Summary

The tool call handling and validation subsystem enforces a clear separation of concerns: `ArgsValidator` owns structural correctness of incoming arguments, `ToolCallHandler` owns business logic and service delegation, and `McpOfMcps` owns protocol routing and response assembly. Validation always occurs before handler invocation, and every code path — including validation failures, handler exceptions, and unknown tool names — produces a well-formed MCP `CallToolResult` with a `text` content item. This design makes each component independently testable through dependency injection and ensures the meta-server never surfaces unhandled exceptions to MCP clients.