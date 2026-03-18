# Adding New Meta-Tools

MCP of MCPs provides a meta-server architecture that aggregates multiple MCP servers into a single intelligent endpoint. Meta-tools are specialized tools exposed by the meta-server itself that provide capabilities beyond simple proxying of underlying server tools. This guide walks through the complete process of adding new meta-tools to the system, from schema definition through request routing and validation.

Meta-tools enable operations like semantic tool discovery, cross-server orchestration, and intelligent tool selection. Understanding how to extend this system allows developers to add sophisticated meta-capabilities that enhance the overall agent experience.

## Architecture Overview

The meta-tool architecture follows a clean, layered design separating concerns across presentation, application, and infrastructure layers. New meta-tools flow through a well-defined pipeline from schema definition to execution.

```mermaid
graph TD
    A[Client Request] --> B[McpOfMcps Server]
    B --> C[ToolCallHandler]
    C --> D{Tool Type?}
    D -->|Meta-Tool| E[ArgsValidator]
    D -->|Server Tool| F[McpClientManager]
    E --> G[Validation Logic]
    G --> H[Tool Handler]
    H --> I[Response]
    F --> J[Proxy to Server]
    J --> I
    B --> K[PromptDefinitions]
    K --> L[Tool Schemas]
```

The system distinguishes between meta-tools (handled internally) and server tools (proxied to underlying MCP servers). Each meta-tool requires coordination across multiple components to ensure proper registration, validation, and execution.

Sources: [src/presentation/McpOfMcps.ts](), [src/application/handlers/ToolCallHandler.ts](), [src/presentation/prompts/PromptDefinitions.ts]()

## Step 1: Define Tool Schema in PromptDefinitions

All meta-tool schemas are centrally defined in `PromptDefinitions.ts`. This module exports standardized JSON Schema definitions that describe the tool's name, description, and input parameters.

### Tool Schema Structure

Each tool definition follows the JSON Schema format with specific conventions:

```mermaid
graph TD
    A[Tool Definition] --> B[name: string]
    A --> C[description: string]
    A --> D[inputSchema]
    D --> E[type: object]
    D --> F[properties]
    D --> G[required array]
    F --> H[Parameter 1]
    F --> I[Parameter 2]
    F --> J[Parameter N]
    H --> K[type]
    H --> L[description]
    H --> M[enum optional]
```

The `PromptDefinitions.ts` file contains a collection of tool definitions exported as constants. For example, the `find_tools` meta-tool is defined as:

```typescript
{
  name: "find_tools",
  description: "Semantic search across all available tools...",
  inputSchema: {
    type: "object",
    properties: {
      query: {
        type: "string",
        description: "Natural language description..."
      },
      limit: {
        type: "number",
        description: "Maximum number of tools to return"
      }
    },
    required: ["query"]
  }
}
```

Sources: [src/presentation/prompts/PromptDefinitions.ts:1-100]()

### Key Schema Elements

| Element | Type | Required | Description |
|---------|------|----------|-------------|
| `name` | string | Yes | Unique identifier for the tool |
| `description` | string | Yes | Clear explanation of tool's purpose and usage |
| `inputSchema.type` | string | Yes | Always "object" for tool parameters |
| `inputSchema.properties` | object | Yes | Map of parameter names to their schemas |
| `inputSchema.required` | array | No | List of required parameter names |

Each property within `inputSchema.properties` should include:
- `type`: JSON Schema type (string, number, boolean, array, object)
- `description`: Clear explanation of the parameter's purpose
- `enum`: Optional array of valid values for enumerated types

Sources: [src/presentation/prompts/PromptDefinitions.ts:20-80]()

### Adding Your Tool Schema

To add a new meta-tool schema:

1. Create a new exported constant in `PromptDefinitions.ts`
2. Follow the existing naming convention (lowercase with underscores)
3. Provide a comprehensive description that explains when and how to use the tool
4. Define all input parameters with clear types and descriptions
5. Mark required parameters in the `required` array

Example structure for a new tool:

```typescript
export const YOUR_TOOL_NAME = {
  name: "your_tool_name",
  description: "Detailed description of what this tool does and when to use it",
  inputSchema: {
    type: "object",
    properties: {
      param1: {
        type: "string",
        description: "Description of param1"
      },
      param2: {
        type: "number",
        description: "Description of param2"
      }
    },
    required: ["param1"]
  }
};
```

Sources: [src/presentation/prompts/PromptDefinitions.ts]()

## Step 2: Add Validation Logic

After defining the schema, implement validation logic in `ArgsValidator.ts` to ensure incoming requests contain valid and properly formatted arguments.

### Validator Architecture

The `ArgsValidator` class provides a centralized validation system with tool-specific validation methods:

```mermaid
graph TD
    A[ToolCallHandler] --> B[ArgsValidator.validate]
    B --> C{Tool Name}
    C -->|find_tools| D[validateFindToolsArgs]
    C -->|list_servers| E[validateListServersArgs]
    C -->|get_server_tools| F[validateGetServerToolsArgs]
    C -->|unknown| G[throw Error]
    D --> H[Check Required]
    D --> I[Check Types]
    D --> J[Return Validated]
    E --> H
    F --> H
```

The validator uses a switch statement to route to specific validation methods based on the tool name:

```typescript
public validate(toolName: string, args: unknown): Record<string, unknown> {
  switch (toolName) {
    case "find_tools":
      return this.validateFindToolsArgs(args);
    case "list_servers":
      return this.validateListServersArgs(args);
    case "get_server_tools":
      return this.validateGetServerToolsArgs(args);
    default:
      throw new Error(`Unknown tool: ${toolName}`);
  }
}
```

Sources: [src/application/validators/ArgsValidator.ts:10-50]()

### Creating Validation Methods

Each tool requires a dedicated validation method following this pattern:

1. **Type Guard**: Check if args is an object
2. **Required Parameters**: Verify all required fields are present
3. **Type Validation**: Ensure each parameter has the correct type
4. **Range/Format Validation**: Check values meet expected constraints
5. **Return Typed Object**: Return validated arguments with proper typing

Example validation method structure:

```typescript
private validateYourToolArgs(args: unknown): YourToolArgs {
  if (!args || typeof args !== "object") {
    throw new Error("Arguments must be an object");
  }

  const params = args as Record<string, unknown>;

  // Check required parameters
  if (!params.requiredParam || typeof params.requiredParam !== "string") {
    throw new Error("requiredParam must be a string");
  }

  // Validate optional parameters with defaults
  const optionalParam = params.optionalParam !== undefined
    ? this.validateOptionalParam(params.optionalParam)
    : DEFAULT_VALUE;

  return {
    requiredParam: params.requiredParam,
    optionalParam
  };
}
```

Sources: [src/application/validators/ArgsValidator.ts:52-120]()

### Validation Best Practices

| Practice | Description | Example |
|----------|-------------|---------|
| Descriptive Errors | Provide clear error messages indicating what's wrong | `"query must be a non-empty string"` |
| Type Safety | Return strongly-typed objects, not `Record<string, unknown>` | Define interface for return type |
| Default Values | Apply sensible defaults for optional parameters | `limit = params.limit ?? 10` |
| Range Checks | Validate numeric ranges and string lengths | `if (limit < 1 || limit > 100)` |
| Enum Validation | Verify enumerated values against allowed sets | `if (!VALID_VALUES.includes(value))` |

Sources: [src/application/validators/ArgsValidator.ts:30-150]()

### Updating the Validator

To add validation for your new tool:

1. Define a TypeScript interface for the validated arguments
2. Add a case to the main `validate` switch statement
3. Implement the tool-specific validation method
4. Add unit tests for validation logic (recommended)

```typescript
// 1. Define interface
interface YourToolArgs {
  requiredParam: string;
  optionalParam?: number;
}

// 2. Add switch case
case "your_tool_name":
  return this.validateYourToolArgs(args);

// 3. Implement validation
private validateYourToolArgs(args: unknown): YourToolArgs {
  // validation logic here
}
```

Sources: [src/application/validators/ArgsValidator.ts]()

## Step 3: Implement Tool Handler

The `ToolCallHandler` class orchestrates tool execution, distinguishing between meta-tools (handled internally) and server tools (proxied to underlying servers).

### Handler Flow

```mermaid
sequenceDiagram
    participant Client
    participant McpOfMcps
    participant ToolCallHandler
    participant ArgsValidator
    participant ServerRegistry
    participant MetaToolLogic

    Client->>+McpOfMcps: callTool(request)
    McpOfMcps->>+ToolCallHandler: handleToolCall(request)
    ToolCallHandler->>+ArgsValidator: validate(toolName, args)
    ArgsValidator-->>-ToolCallHandler: validatedArgs
    
    alt Meta-Tool
        ToolCallHandler->>+MetaToolLogic: execute(validatedArgs)
        MetaToolLogic-->>-ToolCallHandler: result
    else Server Tool
        ToolCallHandler->>+ServerRegistry: proxyToServer(tool, args)
        ServerRegistry-->>-ToolCallHandler: serverResult
    end
    
    ToolCallHandler-->>-McpOfMcps: response
    McpOfMcps-->>-Client: toolResult
```

The handler first validates arguments, then routes to either meta-tool logic or server proxy based on the tool's origin.

Sources: [src/application/handlers/ToolCallHandler.ts:1-100](), [src/presentation/McpOfMcps.ts:150-200]()

### Meta-Tool Detection

The system distinguishes meta-tools from server tools by checking the tool's server name:

```typescript
private isMetaTool(toolName: string): boolean {
  const tool = this.toolRegistry.get(toolName);
  return tool?.serverName === META_SERVER_NAME;
}
```

Meta-tools are registered with a special server name constant that identifies them as system-internal tools rather than proxied tools.

Sources: [src/application/handlers/ToolCallHandler.ts:40-60]()

### Implementing Handler Logic

For each meta-tool, add execution logic in the `ToolCallHandler`:

1. **Validate Arguments**: Use `ArgsValidator` to validate and type-check inputs
2. **Access Dependencies**: Retrieve necessary services (ServerRegistry, ToolRegistry, etc.)
3. **Execute Logic**: Implement the tool's core functionality
4. **Format Response**: Return results in the expected format
5. **Error Handling**: Catch and format errors appropriately

Example handler implementation pattern:

```typescript
async handleToolCall(request: CallToolRequest): Promise<CallToolResult> {
  const { name, arguments: args } = request.params;

  // Validate
  const validatedArgs = this.validator.validate(name, args);

  // Route based on tool type
  if (this.isMetaTool(name)) {
    switch (name) {
      case "your_tool_name":
        return this.handleYourTool(validatedArgs);
      // ... other cases
    }
  } else {
    return this.proxyToServer(name, validatedArgs);
  }
}

private async handleYourTool(
  args: YourToolArgs
): Promise<CallToolResult> {
  try {
    // Access dependencies
    const data = await this.someService.getData(args.requiredParam);
    
    // Execute logic
    const result = this.processData(data, args.optionalParam);
    
    // Format response
    return {
      content: [{
        type: "text",
        text: JSON.stringify(result, null, 2)
      }]
    };
  } catch (error) {
    return {
      content: [{
        type: "text",
        text: `Error: ${error.message}`
      }],
      isError: true
    };
  }
}
```

Sources: [src/application/handlers/ToolCallHandler.ts:70-200]()

### Response Format

All tool handlers must return a `CallToolResult` object with the following structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `content` | array | Yes | Array of content items (text, image, resource) |
| `isError` | boolean | No | Indicates if the result represents an error |
| `_meta` | object | No | Optional metadata about the execution |

The most common response format uses a text content item:

```typescript
{
  content: [{
    type: "text",
    text: "Response data as string (often JSON)"
  }]
}
```

Sources: [src/application/handlers/ToolCallHandler.ts:180-250]()

## Step 4: Register Tool in McpOfMcps

The `McpOfMcps` class serves as the main server implementation and must be updated to expose the new meta-tool to clients.

### Tool Registration Flow

```mermaid
graph TD
    A[McpOfMcps Constructor] --> B[Initialize ToolRegistry]
    A --> C[Initialize ServerRegistry]
    A --> D[Register Meta-Tools]
    D --> E[Create Tool Entity]
    E --> F[Set serverName = META]
    F --> G[Add to ToolRegistry]
    G --> H[Tool Available]
    I[Client: listTools] --> J[Query ToolRegistry]
    J --> K[Filter Meta + Server Tools]
    K --> L[Return Tool List]
```

Meta-tools are registered during server initialization with a special server identifier:

Sources: [src/presentation/McpOfMcps.ts:50-120]()

### Tool Entity Structure

Each tool is represented as a `Tool` entity with specific properties:

```typescript
interface Tool {
  name: string;
  description: string;
  inputSchema: JsonSchema;
  serverName: string;
  annotations?: ToolAnnotations;
}
```

The `serverName` property distinguishes meta-tools from server tools:
- Meta-tools: `serverName = "mcp-of-mcps"` (or defined constant)
- Server tools: `serverName = "[actual-server-name]"`

Sources: [src/domain/entities/Tool.ts:1-50]()

### Registering Your Meta-Tool

To expose your new meta-tool to clients:

1. Import the tool definition from `PromptDefinitions`
2. Create a `Tool` entity with the meta-server name
3. Register it with the `ToolRegistry` during initialization

Example registration in `McpOfMcps.ts`:

```typescript
import { YOUR_TOOL_NAME } from "./prompts/PromptDefinitions";

constructor() {
  // ... other initialization
  
  // Register meta-tools
  this.registerMetaTool({
    name: YOUR_TOOL_NAME.name,
    description: YOUR_TOOL_NAME.description,
    inputSchema: YOUR_TOOL_NAME.inputSchema,
    serverName: META_SERVER_NAME
  });
}

private registerMetaTool(toolDef: ToolDefinition): void {
  const tool = new Tool(
    toolDef.name,
    toolDef.description,
    toolDef.inputSchema,
    toolDef.serverName
  );
  this.toolRegistry.register(tool);
}
```

Sources: [src/presentation/McpOfMcps.ts:80-150]()

### Tool Discovery

Once registered, the tool becomes discoverable through the standard MCP `tools/list` request:

```mermaid
sequenceDiagram
    participant Client
    participant McpOfMcps
    participant ToolRegistry

    Client->>+McpOfMcps: tools/list
    McpOfMcps->>+ToolRegistry: getAllTools()
    ToolRegistry-->>-McpOfMcps: [Tool, Tool, ...]
    McpOfMcps->>McpOfMcps: Filter & Format
    McpOfMcps-->>-Client: {tools: [...]}
```

The response includes all registered meta-tools alongside tools from connected MCP servers, providing a unified tool catalog.

Sources: [src/presentation/McpOfMcps.ts:200-250]()

## Step 5: Integrate with Existing Services

Meta-tools often need to interact with existing system services like `ServerRegistry`, `ToolRegistry`, or `McpClientManager` to access connected servers and their capabilities.

### Service Dependencies

```mermaid
graph TD
    A[Your Meta-Tool] --> B[ServerRegistry]
    A --> C[ToolRegistry]
    A --> D[McpClientManager]
    B --> E[List Servers]
    B --> F[Get Server Info]
    C --> G[Query Tools]
    C --> H[Semantic Search]
    D --> I[Proxy Requests]
    D --> J[Manage Connections]
```

### ServerRegistry Interface

The `ServerRegistry` provides access to connected MCP servers:

```typescript
class ServerRegistry {
  listServers(): ServerInfo[]
  getServer(name: string): ServerInfo | undefined
  getServerCapabilities(name: string): ServerCapabilities
}
```

Use `ServerRegistry` when your meta-tool needs to:
- List available servers
- Query server metadata (name, description, status)
- Check server capabilities
- Route operations to specific servers

Sources: [src/application/services/ServerRegistry.ts:1-100]()

### ToolRegistry Interface

The `ToolRegistry` manages all discoverable tools (both meta and server tools):

```typescript
class ToolRegistry {
  register(tool: Tool): void
  get(name: string): Tool | undefined
  getAll(): Tool[]
  findTools(query: string, limit?: number): Tool[]
}
```

Use `ToolRegistry` when your meta-tool needs to:
- Perform semantic searches across available tools
- Retrieve tool schemas and metadata
- Filter tools by criteria
- Provide tool recommendations

Sources: [src/application/handlers/ToolCallHandler.ts:30-80]()

### McpClientManager Interface

The `McpClientManager` handles low-level communication with connected MCP servers:

```typescript
class McpClientManager {
  callTool(serverName: string, toolName: string, args: unknown): Promise<Result>
  listServerTools(serverName: string): Promise<Tool[]>
  getServerPrompts(serverName: string): Promise<Prompt[]>
}
```

Use `McpClientManager` when your meta-tool needs to:
- Execute tools on remote servers
- Fetch server-specific resources
- Coordinate multi-server operations
- Implement orchestration logic

Sources: [src/infrastructure/mcp/McpClientManager.ts:1-150]()

### Dependency Injection

Services are typically injected through the constructor:

```typescript
class ToolCallHandler {
  constructor(
    private serverRegistry: ServerRegistry,
    private toolRegistry: ToolRegistry,
    private clientManager: McpClientManager,
    private validator: ArgsValidator
  ) {}

  private async handleYourTool(args: YourToolArgs): Promise<CallToolResult> {
    // Access injected dependencies
    const servers = this.serverRegistry.listServers();
    const tools = this.toolRegistry.findTools(args.query);
    const result = await this.clientManager.callTool(/* ... */);
    
    return this.formatResponse(result);
  }
}
```

Sources: [src/application/handlers/ToolCallHandler.ts:10-40]()

## Testing Your Meta-Tool

While comprehensive test files are not provided in the source files, the architecture supports testing at multiple levels:

### Testing Strategy

```mermaid
graph TD
    A[Unit Tests] --> B[Schema Validation]
    A --> C[Argument Validation]
    A --> D[Handler Logic]
    E[Integration Tests] --> F[Tool Registration]
    E --> G[Request/Response Flow]
    E --> H[Service Integration]
    I[End-to-End Tests] --> J[Full Tool Execution]
    I --> K[Error Handling]
    I --> L[Multi-Server Scenarios]
```

### Test Checklist

| Test Level | Components to Test | Focus Areas |
|------------|-------------------|-------------|
| Unit | Schema Definition | Valid JSON Schema format |
| Unit | ArgsValidator | Required params, type checking, error messages |
| Unit | Handler Logic | Business logic, edge cases, error paths |
| Integration | Tool Registration | Correct appearance in tool list |
| Integration | Request Routing | Proper handling in ToolCallHandler |
| Integration | Service Interaction | Correct dependency usage |
| E2E | Full Execution | Complete request/response cycle |
| E2E | Error Scenarios | Invalid inputs, server failures |

### Manual Testing

You can manually test your meta-tool using MCP-compatible clients:

1. Start the MCP of MCPs server
2. Connect a client (e.g., Claude Desktop, MCP Inspector)
3. List tools to verify your tool appears
4. Call your tool with various argument combinations
5. Verify responses match expected format
6. Test error conditions with invalid inputs

Sources: [src/presentation/McpOfMcps.ts](), [src/application/handlers/ToolCallHandler.ts]()

## Best Practices

### Schema Design

- **Clear Descriptions**: Write tool and parameter descriptions from the user's perspective
- **Sensible Defaults**: Provide default values for optional parameters
- **Constrained Inputs**: Use enums for limited value sets
- **Validation-Friendly**: Design schemas that are easy to validate programmatically

### Validation Patterns

- **Fail Fast**: Validate all inputs before executing logic
- **Specific Errors**: Provide actionable error messages indicating exactly what's wrong
- **Type Safety**: Return strongly-typed objects, not generic records
- **Consistent Style**: Follow existing validation patterns in `ArgsValidator`

### Handler Implementation

- **Separation of Concerns**: Keep validation, logic, and formatting distinct
- **Error Handling**: Always catch and format errors appropriately
- **Async Operations**: Use async/await for service calls
- **Resource Cleanup**: Properly handle resource cleanup in error cases

### Performance Considerations

- **Caching**: Cache expensive operations where appropriate
- **Lazy Loading**: Only load data when needed
- **Streaming**: Consider streaming for large responses
- **Timeouts**: Implement timeouts for long-running operations

Sources: [src/application/validators/ArgsValidator.ts](), [src/application/handlers/ToolCallHandler.ts]()

## Example: Complete Meta-Tool Implementation

Here's a complete example of adding a new meta-tool called `analyze_servers` that provides statistics about connected servers:

### 1. Schema Definition (PromptDefinitions.ts)

```typescript
export const ANALYZE_SERVERS = {
  name: "analyze_servers",
  description: "Analyzes connected MCP servers and provides statistics about their capabilities, tools, and status",
  inputSchema: {
    type: "object",
    properties: {
      includeTools: {
        type: "boolean",
        description: "Include detailed tool counts per server"
      },
      sortBy: {
        type: "string",
        enum: ["name", "toolCount", "status"],
        description: "Sort order for server results"
      }
    },
    required: []
  }
};
```

### 2. Validation (ArgsValidator.ts)

```typescript
interface AnalyzeServersArgs {
  includeTools: boolean;
  sortBy: "name" | "toolCount" | "status";
}

// In validate() switch:
case "analyze_servers":
  return this.validateAnalyzeServersArgs(args);

// Validation method:
private validateAnalyzeServersArgs(args: unknown): AnalyzeServersArgs {
  if (!args || typeof args !== "object") {
    throw new Error("Arguments must be an object");
  }

  const params = args as Record<string, unknown>;
  const includeTools = params.includeTools !== undefined
    ? Boolean(params.includeTools)
    : false;

  const validSortOptions = ["name", "toolCount", "status"];
  const sortBy = params.sortBy
    ? String(params.sortBy)
    : "name";

  if (!validSortOptions.includes(sortBy)) {
    throw new Error(`sortBy must be one of: ${validSortOptions.join(", ")}`);
  }

  return { includeTools, sortBy: sortBy as AnalyzeServersArgs["sortBy"] };
}
```

### 3. Handler Logic (ToolCallHandler.ts)

```typescript
// In handleToolCall() switch:
case "analyze_servers":
  return this.handleAnalyzeServers(validatedArgs as AnalyzeServersArgs);

// Handler implementation:
private async handleAnalyzeServers(
  args: AnalyzeServersArgs
): Promise<CallToolResult> {
  try {
    const servers = this.serverRegistry.listServers();
    const analysis = servers.map(server => {
      const serverTools = this.toolRegistry.getAll()
        .filter(t => t.serverName === server.name);
      
      return {
        name: server.name,
        status: server.status,
        toolCount: serverTools.length,
        tools: args.includeTools ? serverTools.map(t => t.name) : undefined
      };
    });

    // Sort results
    analysis.sort((a, b) => {
      switch (args.sortBy) {
        case "toolCount":
          return b.toolCount - a.toolCount;
        case "status":
          return a.status.localeCompare(b.status);
        default:
          return a.name.localeCompare(b.name);
      }
    });

    return {
      content: [{
        type: "text",
        text: JSON.stringify({
          totalServers: servers.length,
          servers: analysis
        }, null, 2)
      }]
    };
  } catch (error) {
    return {
      content: [{
        type: "text",
        text: `Error analyzing servers: ${error.message}`
      }],
      isError: true
    };
  }
}
```

### 4. Registration (McpOfMcps.ts)

```typescript
import { ANALYZE_SERVERS } from "./prompts/PromptDefinitions";

// In constructor or initialization:
this.registerMetaTool({
  name: ANALYZE_SERVERS.name,
  description: ANALYZE_SERVERS.description,
  inputSchema: ANALYZE_SERVERS.inputSchema,
  serverName: META_SERVER_NAME
});
```

This complete example demonstrates all four steps working together to create a functional meta-tool.

Sources: [src/presentation/prompts/PromptDefinitions.ts](), [src/application/validators/ArgsValidator.ts](), [src/application/handlers/ToolCallHandler.ts](), [src/presentation/McpOfMcps.ts]()

## Summary

Adding new meta-tools to MCP of MCPs follows a structured, layered approach:

1. **Define the schema** in `PromptDefinitions.ts` with clear descriptions and properly-typed parameters
2. **Implement validation** in `ArgsValidator.ts` to ensure type-safe, validated inputs
3. **Create handler logic** in `ToolCallHandler.ts` to execute the tool's functionality
4. **Register the tool** in `McpOfMcps.ts` to make it discoverable to clients

This architecture ensures separation of concerns, type safety, and maintainability. Meta-tools can leverage existing services like `ServerRegistry`, `ToolRegistry`, and `McpClientManager` to provide sophisticated functionality that spans multiple connected MCP servers.

By following this guide and adhering to established patterns, developers can extend MCP of MCPs with powerful new capabilities that enhance the agent experience while maintaining the system's clean architecture and robust validation.

Sources: [src/presentation/prompts/PromptDefinitions.ts](), [src/application/validators/ArgsValidator.ts](), [src/application/handlers/ToolCallHandler.ts](), [src/presentation/McpOfMcps.ts](), [src/application/services/ServerRegistry.ts]()