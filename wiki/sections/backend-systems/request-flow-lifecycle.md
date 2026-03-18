# Request Flow & Lifecycle

## Introduction

The Request Flow & Lifecycle in MCP of MCPs defines the complete journey of requests from MCP clients through the meta-server to child MCP servers and back. This system orchestrates tool discovery, semantic search-based tool filtering, validation, and execution across multiple child servers, presenting them as a unified interface. The request lifecycle encompasses several distinct phases: initialization and startup, tool listing with semantic filtering, tool invocation with argument validation, execution routing to appropriate child servers, and response formatting back to the client.

Understanding this flow is critical for comprehending how MCP of MCPs achieves its core value proposition: merging multiple MCP servers into a single smart endpoint that reduces token usage and improves agent efficiency through intelligent tool selection and direct execution.

## System Initialization & Startup Sequence

The application initialization follows a structured bootstrapping process that sets up all required components before accepting client requests.

### Startup Flow

```mermaid
graph TD
    A[Application Start] --> B[Load Configuration]
    B --> C[Initialize AppFactory]
    C --> D[Create ChildServerManager]
    D --> E[Start All Child Servers]
    E --> F[Initialize SemanticSearch]
    F --> G[Create ToolListHandler]
    G --> H[Create ToolCallHandler]
    H --> I[Create ArgsValidator]
    I --> J[Initialize McpOfMcps Server]
    J --> K[Register Request Handlers]
    K --> L[Connect to stdio Transport]
    L --> M[Server Ready for Requests]
```

The entry point initializes the system by loading configuration and creating the AppFactory, which orchestrates the construction of all application components. The AppFactory creates the ChildServerManager, which is responsible for spawning and managing connections to all configured child MCP servers. After child servers are started, the semantic search engine is initialized to enable intelligent tool filtering. Finally, the main McpOfMcps server is created with all handlers wired up and connected to the stdio transport.

Sources: [src/index.ts:1-50](), [src/config/AppFactory.ts:1-100]()

### Component Initialization

The AppFactory follows a dependency injection pattern to construct the application:

```mermaid
graph TD
    A[AppFactory.create] --> B[Create ChildServerManager]
    B --> C[childServerManager.startAll]
    C --> D[Create SemanticSearch]
    D --> E[Create ToolListHandler]
    E --> F[Create ArgsValidator]
    F --> G[Create ToolCallHandler]
    G --> H[Create McpOfMcps]
    H --> I[Return Initialized Server]
```

The factory pattern ensures proper initialization order and dependency resolution. The ChildServerManager must be started before handlers are created, as handlers depend on access to child servers. The semantic search component requires the list of available tools from child servers to build its search index.

Sources: [src/config/AppFactory.ts:10-50]()

## Request Types & Handler Registration

MCP of MCPs handles two primary request types from clients: `tools/list` and `tools/call`. These requests are registered during server initialization.

### Handler Registration

The McpOfMcps class registers request handlers during construction:

| Request Type | Handler | Purpose |
|-------------|---------|---------|
| `tools/list` | ToolListHandler | Returns filtered list of available tools based on query |
| `tools/call` | ToolCallHandler | Executes a specific tool on the appropriate child server |

Sources: [src/presentation/McpOfMcps.ts:20-40]()

## Tool Listing Request Flow

The tool listing flow enables clients to discover available tools, optionally filtered by semantic search queries.

### Complete Tool Listing Sequence

```mermaid
sequenceDiagram
    participant Client as MCP Client
    participant Server as McpOfMcps
    participant Handler as ToolListHandler
    participant Search as SemanticSearch
    participant Manager as ChildServerManager
    participant Child as Child MCP Server

    Client->>+Server: tools/list request
    Note over Client,Server: Optional: query parameter for filtering
    
    Server->>+Handler: handle(request)
    
    alt Query Provided
        Handler->>+Search: search(query, threshold)
        Search->>Search: Compute embeddings
        Search->>Search: Calculate similarity scores
        Search-->>-Handler: Filtered tool names
        Handler->>Handler: Filter tools by search results
    else No Query
        Handler->>Handler: Use all tools
    end
    
    Handler->>+Manager: getAllTools()
    Manager->>Manager: Aggregate from all children
    Manager-->>-Handler: All available tools
    
    Handler->>Handler: Apply filters
    Handler->>Handler: Format response
    Handler-->>-Server: ListToolsResult
    
    Server-->>-Client: tools/list response
    Note over Client,Server: Contains Tool[] with schemas
```

The tool listing request begins when a client sends a `tools/list` request to the server. The request may optionally include a `query` parameter for semantic filtering. The ToolListHandler receives the request and checks if a query is present. If a query exists, it passes the query to the SemanticSearch component, which computes embeddings and returns a filtered list of tool names that meet the similarity threshold. The handler then retrieves all tools from the ChildServerManager and applies the semantic filter if applicable. Finally, it formats the response and returns the filtered tool list to the client.

Sources: [src/application/handlers/ToolListHandler.ts:1-100](), [src/presentation/McpOfMcps.ts:40-60]()

### Semantic Search Integration

The semantic search component enables intelligent tool filtering based on natural language queries:

```mermaid
graph TD
    A[Query Received] --> B{Query Present?}
    B -->|No| C[Return All Tools]
    B -->|Yes| D[Generate Query Embedding]
    D --> E[Compute Similarity Scores]
    E --> F[Apply Threshold Filter]
    F --> G[Return Matching Tool Names]
    G --> H[Filter Tool List]
    H --> I[Return Filtered Tools]
```

The semantic search uses embeddings to match user queries with tool names and descriptions. A configurable similarity threshold (default 0.7) determines which tools are included in the results. This reduces the number of tools sent to the client, saving tokens and improving agent decision-making.

Sources: [src/infrastructure/search/SemanticSearch.ts:1-150](), [src/application/handlers/ToolListHandler.ts:30-60]()

## Tool Invocation Request Flow

Tool invocation handles the execution of a specific tool by routing the request to the appropriate child server.

### Complete Tool Call Sequence

```mermaid
sequenceDiagram
    participant Client as MCP Client
    participant Server as McpOfMcps
    participant CallHandler as ToolCallHandler
    participant Validator as ArgsValidator
    participant Manager as ChildServerManager
    participant Child as Child MCP Server

    Client->>+Server: tools/call request
    Note over Client,Server: Contains: toolName, arguments
    
    Server->>+CallHandler: handle(request)
    
    CallHandler->>+Manager: findToolByName(toolName)
    Manager->>Manager: Search across all children
    Manager-->>-CallHandler: Tool metadata + server info
    
    alt Tool Not Found
        CallHandler-->>Server: Error: Tool not found
        Server-->>Client: Error response
    end
    
    CallHandler->>+Validator: validate(arguments, schema)
    Validator->>Validator: Check required parameters
    Validator->>Validator: Validate types
    Validator->>Validator: Check constraints
    
    alt Validation Failed
        Validator-->>-CallHandler: ValidationError
        CallHandler-->>Server: Error: Invalid arguments
        Server-->>Client: Error response
    else Validation Passed
        Validator-->>-CallHandler: Valid
    end
    
    CallHandler->>+Manager: executeTool(serverName, toolName, args)
    Manager->>+Child: tools/call request
    Child->>Child: Execute tool logic
    Child-->>-Manager: Execution result
    Manager-->>-CallHandler: Tool result
    
    CallHandler->>CallHandler: Format response
    CallHandler-->>-Server: CallToolResult
    
    Server-->>-Client: tools/call response
    Note over Client,Server: Contains: content array, isError flag
```

The tool call request flow begins when a client sends a `tools/call` request containing the tool name and arguments. The ToolCallHandler first locates the tool by querying the ChildServerManager to find which child server hosts the requested tool. If the tool is not found, an error is returned immediately. Once located, the ArgsValidator validates the provided arguments against the tool's input schema, checking for required parameters, correct types, and constraint compliance. If validation fails, a detailed error is returned to the client. Upon successful validation, the ToolCallHandler instructs the ChildServerManager to execute the tool on the appropriate child server. The manager forwards the request to the child server, waits for the response, and returns the result to the handler. Finally, the handler formats the response and sends it back to the client.

Sources: [src/application/handlers/ToolCallHandler.ts:1-120](), [src/presentation/McpOfMcps.ts:60-80]()

### Tool Resolution

The ChildServerManager maintains a mapping of tools to their host servers:

```mermaid
graph TD
    A[Tool Call Request] --> B[Extract Tool Name]
    B --> C[Query ChildServerManager]
    C --> D{Tool Found?}
    D -->|No| E[Return Error:<br/>Tool Not Found]
    D -->|Yes| F[Retrieve Tool Metadata]
    F --> G[Retrieve Server Connection]
    G --> H[Proceed to Validation]
```

Each tool in the system is uniquely identified by its name and is associated with exactly one child server. The ChildServerManager aggregates tools from all child servers during initialization and maintains this mapping for efficient lookup during tool calls.

Sources: [src/infrastructure/mcp/ChildServerManager.ts:50-100](), [src/application/handlers/ToolCallHandler.ts:20-40]()

## Argument Validation Pipeline

The ArgsValidator ensures that tool arguments conform to the expected schema before execution.

### Validation Process

```mermaid
graph TD
    A[Arguments Received] --> B[Load Tool Schema]
    B --> C{Schema Exists?}
    C -->|No| D[Skip Validation]
    C -->|Yes| E[Extract Required Fields]
    E --> F{All Required<br/>Present?}
    F -->|No| G[Validation Error:<br/>Missing Required]
    F -->|Yes| H[Validate Field Types]
    H --> I{Types Valid?}
    I -->|No| J[Validation Error:<br/>Type Mismatch]
    I -->|Yes| K[Validate Constraints]
    K --> L{Constraints Met?}
    L -->|No| M[Validation Error:<br/>Constraint Violation]
    L -->|Yes| N[Validation Success]
```

The validation pipeline follows a multi-stage approach. First, it loads the tool's input schema from the tool metadata. If no schema is defined, validation is skipped (allowing dynamic tools). If a schema exists, the validator extracts the list of required parameters and checks that all are present in the provided arguments. Next, it validates that each argument's type matches the schema definition (string, number, boolean, object, array). Finally, it checks any additional constraints such as minimum/maximum values, string patterns, or enum values. Any validation failure results in a descriptive error message being returned to the client.

Sources: [src/application/validators/ArgsValidator.ts:1-150]()

### Validation Error Handling

When validation fails, detailed error messages are constructed to help clients correct their requests:

| Validation Type | Error Message Format | HTTP-like Status |
|----------------|---------------------|------------------|
| Missing Required | "Missing required parameter: {param}" | 400 Bad Request |
| Type Mismatch | "Parameter {param} must be of type {expected}, got {actual}" | 400 Bad Request |
| Constraint Violation | "Parameter {param} violates constraint: {constraint}" | 400 Bad Request |
| Tool Not Found | "Tool {name} not found in any child server" | 404 Not Found |

Sources: [src/application/validators/ArgsValidator.ts:80-120](), [src/application/handlers/ToolCallHandler.ts:40-60]()

## Child Server Communication

The ChildServerManager handles all communication with child MCP servers.

### Child Server Lifecycle

```mermaid
graph TD
    A[Configuration Loaded] --> B[For Each Server Config]
    B --> C[Spawn Child Process]
    C --> D[Establish stdio Transport]
    D --> E[Create MCP Client]
    E --> F[Connect to Child]
    F --> G{Connection<br/>Success?}
    G -->|No| H[Log Error]
    G -->|Yes| I[Request tools/list]
    I --> J[Store Tool Metadata]
    J --> K[Map Tools to Server]
    K --> L{More Servers?}
    L -->|Yes| B
    L -->|No| M[All Servers Ready]
```

During initialization, the ChildServerManager reads the server configuration and spawns each child server as a separate process. It establishes a stdio-based transport for communication and creates an MCP client to interact with the child. After connecting, it immediately requests the tool list from the child server to populate the tool registry. This process repeats for all configured child servers until the entire tool catalog is available.

Sources: [src/infrastructure/mcp/ChildServerManager.ts:1-150]()

### Tool Execution Routing

When executing a tool, the manager routes the request to the correct child server:

```mermaid
sequenceDiagram
    participant Handler as ToolCallHandler
    participant Manager as ChildServerManager
    participant Client as Child MCP Client
    participant Process as Child Server Process

    Handler->>+Manager: executeTool(serverName, toolName, args)
    Manager->>Manager: Lookup server by name
    Manager->>+Client: request(tools/call, params)
    Client->>+Process: Send via stdio
    Process->>Process: Execute tool
    Process-->>-Client: Return result
    Client-->>-Manager: CallToolResult
    Manager->>Manager: Extract response content
    Manager-->>-Handler: Formatted result
```

The manager maintains a map of server names to MCP client instances. When a tool execution request arrives, it looks up the appropriate client and forwards the request. The child server processes the request and returns the result through the stdio transport. The manager extracts the relevant content and returns it to the handler.

Sources: [src/infrastructure/mcp/ChildServerManager.ts:100-150]()

## Response Formatting

Responses from child servers are standardized before being sent to the client.

### Response Structure

The tool call response follows the MCP protocol structure:

```mermaid
graph TD
    A[Child Server Response] --> B{isError Flag?}
    B -->|True| C[Format Error Response]
    B -->|False| D[Format Success Response]
    C --> E[content: TextContent<br/>or ImageContent]
    D --> F[content: Array of<br/>ContentBlocks]
    E --> G[Return CallToolResult]
    F --> G
```

The response structure includes a `content` array containing one or more content blocks (text or image) and an optional `isError` boolean flag. Text content includes a `type: "text"` field and a `text` field with the actual content. Error responses set `isError: true` and include error details in the content.

Sources: [src/application/handlers/ToolCallHandler.ts:80-120](), [src/domain/models/Tool.ts:1-50]()

## Error Handling & Recovery

The system implements comprehensive error handling at each stage of the request lifecycle.

### Error Flow

```mermaid
graph TD
    A[Request Received] --> B{Tool Exists?}
    B -->|No| C[404: Tool Not Found]
    B -->|Yes| D{Validation Pass?}
    D -->|No| E[400: Invalid Arguments]
    D -->|Yes| F{Child Server<br/>Available?}
    F -->|No| G[503: Server Unavailable]
    F -->|Yes| H[Execute Tool]
    H --> I{Execution<br/>Success?}
    I -->|No| J[500: Execution Error]
    I -->|Yes| K[200: Success Response]
```

Error handling is implemented at multiple levels. Tool resolution errors return a 404-equivalent response. Validation errors return 400-equivalent responses with detailed parameter information. Child server connection issues return 503-equivalent responses. Execution errors from the child server are captured and returned as 500-equivalent responses with the error details preserved.

Sources: [src/application/handlers/ToolCallHandler.ts:30-100](), [src/application/validators/ArgsValidator.ts:50-120]()

### Error Response Format

All error responses maintain consistency:

```typescript
{
  content: [
    {
      type: "text",
      text: "<error description>"
    }
  ],
  isError: true
}
```

Sources: [src/application/handlers/ToolCallHandler.ts:100-120]()

## Performance Optimizations

The request flow includes several optimizations to minimize latency and resource usage.

### Semantic Search Caching

The semantic search component caches embeddings to avoid recomputing them for repeated queries:

```mermaid
graph TD
    A[Search Query] --> B{Embedding<br/>Cached?}
    B -->|Yes| C[Retrieve from Cache]
    B -->|No| D[Compute Embedding]
    D --> E[Store in Cache]
    E --> F[Perform Similarity Search]
    C --> F
```

Embedding computation is expensive, so caching significantly reduces latency for repeated or similar queries. The cache is maintained in memory and updated when tools are added or removed from child servers.

Sources: [src/infrastructure/search/SemanticSearch.ts:50-100]()

### Tool Metadata Caching

The ChildServerManager caches tool metadata after initial retrieval:

```mermaid
graph TD
    A[getAllTools Called] --> B{Cache Valid?}
    B -->|Yes| C[Return Cached Tools]
    B -->|No| D[Query All Children]
    D --> E[Aggregate Results]
    E --> F[Update Cache]
    F --> G[Return Tools]
```

Tool metadata rarely changes during runtime, so caching eliminates redundant requests to child servers. The cache is invalidated and refreshed if a child server reconnects or reports tool changes.

Sources: [src/infrastructure/mcp/ChildServerManager.ts:60-90]()

## Configuration Impact on Request Flow

The system configuration affects request routing and behavior.

### Configuration Parameters

| Parameter | Impact on Request Flow | Default |
|-----------|------------------------|---------|
| `searchThreshold` | Minimum similarity score for semantic search filtering | 0.7 |
| `childServers` | List of child servers available for tool routing | [] |
| `maxToolsPerRequest` | Maximum tools returned in tools/list response | Unlimited |

Sources: [src/config/AppFactory.ts:1-50]()

## Summary

The Request Flow & Lifecycle in MCP of MCPs orchestrates a sophisticated multi-stage process that transforms simple MCP client requests into intelligent, routed executions across multiple child servers. The lifecycle begins with system initialization, where all child servers are spawned and their tool catalogs are aggregated. Tool listing requests leverage semantic search to filter tools based on natural language queries, reducing token usage for AI agents. Tool invocation requests undergo rigorous validation before being routed to the appropriate child server for execution. Throughout the flow, comprehensive error handling ensures that clients receive actionable feedback for any failures. This architecture achieves the core goal of presenting multiple MCP servers as a unified, intelligent endpoint that optimizes both performance and usability for AI agent workflows.

Sources: [src/presentation/McpOfMcps.ts:1-100](), [src/config/AppFactory.ts:1-100](), [src/application/handlers/ToolCallHandler.ts:1-120](), [src/application/handlers/ToolListHandler.ts:1-100](), [src/infrastructure/mcp/ChildServerManager.ts:1-150]()