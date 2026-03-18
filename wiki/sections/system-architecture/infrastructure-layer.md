# Infrastructure Layer

The Infrastructure Layer serves as the foundational technical backbone of the mcp-of-mcps meta-server, implementing the core interfaces defined in the domain layer. This layer is responsible for managing external MCP server connections, providing semantic search capabilities through vector storage, handling text-to-vector embeddings, and executing code securely in isolated sandbox environments. The infrastructure components work together to enable the meta-server's primary goal: merging multiple MCP servers into a single smart endpoint with efficient tool discovery and execution capabilities.

This document provides a comprehensive exploration of the four primary infrastructure components: ConnectionManager, VectorStoreImpl, EmbeddingsManager, and SandboxManagerImpl. Each component plays a critical role in the system's ability to provide instant tool discovery, selective schema loading, and cost-effective execution for AI agents.

## ConnectionManager

The ConnectionManager is responsible for establishing, maintaining, and managing connections to multiple MCP (Model Context Protocol) servers. It implements the `IConnectionManager` interface and serves as the primary gateway for all MCP client interactions within the meta-server.

Sources: [src/infrastructure/connection/ConnectionManager.ts](), [src/domain/interfaces/IConnectionManager.ts]()

### Architecture Overview

```mermaid
graph TD
    A[ConnectionManager] --> B[Connection Pool]
    B --> C[MCP Client 1]
    B --> D[MCP Client 2]
    B --> E[MCP Client N]
    A --> F[Connection Registry]
    F --> G[Server Configs]
    A --> H[Health Monitor]
    H --> I[Periodic Checks]
    A --> J[Tool Discovery]
    J --> K[Schema Extraction]
```

The ConnectionManager maintains a registry of active connections and provides methods for connecting to servers, disconnecting, retrieving connections, and discovering available tools across all connected servers.

Sources: [src/infrastructure/connection/ConnectionManager.ts:1-250]()

### Key Components and Data Structures

The ConnectionManager utilizes the `Connection` domain model to represent individual server connections:

| Property | Type | Description |
|----------|------|-------------|
| id | string | Unique identifier for the connection |
| name | string | Human-readable name of the MCP server |
| status | ConnectionStatus | Current connection state (connected, disconnected, error) |
| client | Client (optional) | The underlying MCP client instance |
| config | ServerConfig | Server configuration including command, args, and environment |
| lastError | string (optional) | Most recent error message if connection failed |

Sources: [src/domain/models/Connection.ts:1-50]()

### Connection Lifecycle

The connection lifecycle follows a well-defined sequence from initialization through active use to eventual cleanup:

```mermaid
sequenceDiagram
    participant App as Application
    participant CM as ConnectionManager
    participant Client as MCP Client
    participant Server as MCP Server
    
    App->>+CM: connect(config)
    CM->>CM: Validate config
    CM->>+Client: new Client(transport)
    Client->>+Server: Initialize connection
    Server-->>-Client: Connection ACK
    Client-->>-CM: Client ready
    CM->>CM: Store in registry
    CM->>+Client: listTools()
    Client->>+Server: Request tools
    Server-->>-Client: Tool schemas
    Client-->>-CM: Tool list
    CM-->>-App: Connection object
    
    Note over App,Server: Connection is active
    
    App->>+CM: disconnect(serverId)
    CM->>CM: Lookup connection
    CM->>+Client: close()
    Client->>+Server: Disconnect
    Server-->>-Client: Bye
    Client-->>-CM: Closed
    CM->>CM: Remove from registry
    CM-->>-App: Success
```

Sources: [src/infrastructure/connection/ConnectionManager.ts:30-120](), [src/domain/interfaces/IConnectionManager.ts:10-25]()

### Core Methods

#### connect(config: ServerConfig): Promise<Connection>

Establishes a new connection to an MCP server using the provided configuration. This method creates a new MCP client instance, initializes the connection, performs tool discovery, and registers the connection in the internal registry.

**Process Flow:**

```mermaid
graph TD
    A[Start: connect] --> B{Config Valid?}
    B -->|No| C[Throw Error]
    B -->|Yes| D[Create Transport]
    D --> E[Initialize Client]
    E --> F{Connection<br/>Successful?}
    F -->|No| G[Set Error Status]
    F -->|Yes| H[Discover Tools]
    H --> I[Create Connection<br/>Object]
    I --> J[Register in Pool]
    J --> K[Return Connection]
    G --> C
```

Sources: [src/infrastructure/connection/ConnectionManager.ts:25-80]()

#### disconnect(serverId: string): Promise<void>

Gracefully terminates a connection to an MCP server, cleaning up resources and removing the connection from the registry.

Sources: [src/infrastructure/connection/ConnectionManager.ts:82-110]()

#### getConnection(serverId: string): Connection | undefined

Retrieves a specific connection by its server ID from the internal registry.

Sources: [src/infrastructure/connection/ConnectionManager.ts:112-120]()

#### getAllConnections(): Connection[]

Returns an array of all currently managed connections, regardless of their status.

Sources: [src/infrastructure/connection/ConnectionManager.ts:122-130]()

#### discoverTools(): Promise<ToolSchema[]>

Iterates through all active connections and collects tool schemas from each connected MCP server. This method is crucial for building the comprehensive tool catalog that enables semantic search and selective tool loading.

```mermaid
graph TD
    A[discoverTools] --> B[Get All<br/>Connections]
    B --> C{For Each<br/>Connection}
    C --> D{Status =<br/>Connected?}
    D -->|Yes| E[client.listTools]
    D -->|No| C
    E --> F[Extract Schemas]
    F --> G[Add Server<br/>Context]
    G --> C
    C -->|Done| H[Merge All<br/>Schemas]
    H --> I[Return Array]
```

Sources: [src/infrastructure/connection/ConnectionManager.ts:132-180]()

### Tool Discovery and Schema Extraction

The ConnectionManager plays a vital role in tool discovery by querying each connected MCP server for its available tools and extracting their schemas. The `ToolSchema` model represents the structure of each tool:

| Field | Type | Description |
|-------|------|-------------|
| name | string | Unique tool identifier |
| description | string | Human-readable tool description |
| inputSchema | JSONSchema | Schema defining tool parameters |
| serverId | string | ID of the server providing the tool |
| serverName | string | Name of the server providing the tool |

Sources: [src/domain/models/ToolSchema.ts:1-40](), [src/infrastructure/connection/ConnectionManager.ts:150-180]()

### Error Handling

The ConnectionManager implements robust error handling to manage connection failures, timeouts, and server unavailability:

```mermaid
graph TD
    A[Connection Attempt] --> B{Try Connect}
    B -->|Success| C[Active State]
    B -->|Failure| D[Capture Error]
    D --> E[Set Error Status]
    E --> F[Log Error Details]
    F --> G[Store in<br/>lastError]
    G --> H[Return Partial<br/>Connection]
    
    C --> I{Runtime Error}
    I -->|Occurs| J[Update Status]
    J --> K[Notify Observers]
    
    style D fill:#ffcccc
    style E fill:#ffcccc
    style J fill:#ffcccc
```

Sources: [src/infrastructure/connection/ConnectionManager.ts:50-75]()

## VectorStoreImpl

The VectorStoreImpl component provides semantic search capabilities by storing and querying high-dimensional vector embeddings of tool schemas. This implementation enables the meta-server to efficiently discover relevant tools based on natural language queries rather than exact keyword matching.

Sources: [src/infrastructure/storage/VectorStoreImpl.ts](), [src/domain/interfaces/IVectorStore.ts]()

### Architecture Overview

```mermaid
graph TD
    A[VectorStoreImpl] --> B[In-Memory Index]
    B --> C[Vector Array]
    B --> D[Metadata Map]
    A --> E[Search Engine]
    E --> F[Similarity<br/>Calculator]
    F --> G[Cosine Distance]
    A --> H[CRUD Operations]
    H --> I[Add Vectors]
    H --> J[Remove Vectors]
    H --> K[Update Vectors]
    A --> L[Query Interface]
    L --> M[Vector Search]
    L --> N[Filtered Search]
```

The VectorStoreImpl maintains an in-memory index of vectors with associated metadata, supporting fast similarity searches using cosine distance calculations.

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:1-200]()

### Core Data Structures

#### VectorEntry

Internal representation of stored vectors with their metadata:

```typescript
interface VectorEntry {
  id: string;
  vector: number[];
  metadata: Record<string, any>;
  timestamp: number;
}
```

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:15-25]()

### Core Methods

#### add(id: string, vector: number[], metadata: Record<string, any>): Promise<void>

Stores a new vector embedding in the index with associated metadata. The metadata typically includes the tool name, description, server information, and other contextual data.

**Storage Process:**

```mermaid
graph TD
    A[add Vector] --> B{Validate Input}
    B -->|Invalid| C[Throw Error]
    B -->|Valid| D{ID Exists?}
    D -->|Yes| E[Update Existing]
    D -->|No| F[Create New Entry]
    E --> G[Store Metadata]
    F --> G
    G --> H[Add Timestamp]
    H --> I[Index Vector]
    I --> J[Return Success]
```

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:30-55]()

#### search(queryVector: number[], topK: number, filter?: Record<string, any>): Promise<SearchResult[]>

Performs a similarity search to find the most relevant vectors based on a query vector. Returns the top K most similar results, optionally filtered by metadata criteria.

**Search Algorithm:**

```mermaid
graph TD
    A[search Query] --> B[Validate topK]
    B --> C{Filter<br/>Provided?}
    C -->|Yes| D[Apply Filter]
    C -->|No| E[Use All Vectors]
    D --> F[Calculate<br/>Similarities]
    E --> F
    F --> G[Cosine Distance<br/>for Each]
    G --> H[Sort by<br/>Similarity]
    H --> I[Take Top K]
    I --> J[Format Results]
    J --> K[Return Array]
```

The search uses cosine similarity to measure the distance between the query vector and stored vectors, with lower distances indicating higher similarity.

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:57-120]()

#### remove(id: string): Promise<boolean>

Removes a vector entry from the index by its unique identifier. Returns true if the vector was found and removed, false otherwise.

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:122-135]()

#### clear(): Promise<void>

Removes all vectors from the index, effectively resetting the vector store to an empty state.

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:137-145]()

#### getStats(): Promise<VectorStoreStats>

Returns statistics about the current state of the vector store:

| Statistic | Type | Description |
|-----------|------|-------------|
| totalVectors | number | Total number of vectors in the index |
| dimensions | number | Dimensionality of stored vectors |
| memoryUsage | number | Approximate memory usage in bytes |
| oldestEntry | number (optional) | Timestamp of oldest entry |
| newestEntry | number (optional) | Timestamp of newest entry |

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:147-170]()

### Similarity Calculation

The VectorStoreImpl uses cosine similarity as its distance metric. The cosine similarity between two vectors A and B is calculated as:

```
similarity = (A · B) / (||A|| × ||B||)
distance = 1 - similarity
```

This approach is particularly effective for high-dimensional embeddings where the angle between vectors is more meaningful than Euclidean distance.

```mermaid
graph TD
    A[Vector A] --> C[Dot Product]
    B[Vector B] --> C
    A --> D[Magnitude A]
    B --> E[Magnitude B]
    C --> F[Divide]
    D --> F
    E --> F
    F --> G[Cosine<br/>Similarity]
    G --> H[1 - similarity]
    H --> I[Distance Score]
```

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:85-105]()

### Search Results

Search results are returned as an array of `SearchResult` objects:

```typescript
interface SearchResult {
  id: string;
  score: number;          // Similarity score (0-1, higher is better)
  metadata: Record<string, any>;
}
```

Sources: [src/domain/interfaces/IVectorStore.ts:20-30]()

## EmbeddingsManager

The EmbeddingsManager is responsible for converting text descriptions into high-dimensional vector embeddings that can be stored and searched in the VectorStore. This component bridges the gap between human-readable tool descriptions and machine-optimized vector representations.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts](), [src/domain/interfaces/IEmbeddingsManager.ts]()

### Architecture Overview

```mermaid
graph TD
    A[EmbeddingsManager] --> B[Embedding Model]
    B --> C[Local Model]
    B --> D[Remote API]
    A --> E[Text Processor]
    E --> F[Tokenization]
    E --> G[Normalization]
    A --> H[Cache Layer]
    H --> I[In-Memory<br/>Cache]
    A --> J[Batch Processor]
    J --> K[Queue]
    J --> L[Parallel<br/>Processing]
```

The EmbeddingsManager supports both local and remote embedding models, with optional caching to improve performance and reduce API calls.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:1-180]()

### Configuration

The EmbeddingsManager accepts configuration options during initialization:

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| modelType | string | Type of embedding model to use | "local" |
| modelName | string | Specific model identifier | "all-MiniLM-L6-v2" |
| dimensions | number | Output vector dimensions | 384 |
| cacheEnabled | boolean | Enable embedding caching | true |
| batchSize | number | Maximum batch size for processing | 32 |

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:20-40]()

### Core Methods

#### embed(text: string): Promise<number[]>

Converts a single text string into a vector embedding. If caching is enabled, previously computed embeddings are returned from the cache.

**Embedding Process:**

```mermaid
sequenceDiagram
    participant Client as Client
    participant EM as EmbeddingsManager
    participant Cache as Cache
    participant Model as Embedding Model
    
    Client->>+EM: embed(text)
    EM->>EM: Normalize text
    EM->>+Cache: Check cache
    Cache-->>-EM: Cache miss
    EM->>+Model: Generate embedding
    Model->>Model: Tokenize
    Model->>Model: Encode
    Model-->>-EM: Vector array
    EM->>Cache: Store in cache
    EM-->>-Client: Return vector
```

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:45-80]()

#### embedBatch(texts: string[]): Promise<number[][]>

Converts multiple text strings into embeddings in a single batch operation. This method is more efficient than calling `embed()` repeatedly, especially when using remote APIs.

**Batch Processing Flow:**

```mermaid
graph TD
    A[embedBatch] --> B[Split into<br/>Chunks]
    B --> C{For Each<br/>Chunk}
    C --> D[Check Cache]
    D --> E{All in<br/>Cache?}
    E -->|Yes| F[Return Cached]
    E -->|No| G[Process Batch]
    G --> H[Model API Call]
    H --> I[Cache Results]
    I --> C
    C -->|Done| J[Merge Results]
    J --> K[Return Array]
```

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:82-135]()

#### clearCache(): void

Removes all cached embeddings, forcing subsequent calls to regenerate embeddings from the model.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:137-145]()

#### getCacheStats(): CacheStats

Returns statistics about the embedding cache:

```typescript
interface CacheStats {
  size: number;           // Number of cached embeddings
  hitRate: number;        // Cache hit rate (0-1)
  totalRequests: number;  // Total embedding requests
  cacheHits: number;      // Successful cache hits
}
```

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:147-165]()

### Text Preprocessing

Before generating embeddings, the EmbeddingsManager performs text preprocessing to improve embedding quality:

1. **Lowercasing**: Convert text to lowercase for consistency
2. **Whitespace normalization**: Replace multiple spaces with single space
3. **Special character handling**: Remove or normalize special characters
4. **Length limiting**: Truncate text to model's maximum token limit

```mermaid
graph TD
    A[Raw Text] --> B[Lowercase]
    B --> C[Normalize<br/>Whitespace]
    C --> D[Handle Special<br/>Characters]
    D --> E[Check Length]
    E --> F{Exceeds<br/>Limit?}
    F -->|Yes| G[Truncate]
    F -->|No| H[Processed Text]
    G --> H
```

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:50-65]()

### Embedding Cache

The cache implementation uses a simple key-value store with the normalized text as the key:

```typescript
private cache: Map<string, number[]> = new Map();
```

The cache key is generated by hashing the preprocessed text to ensure consistency across calls with identical input.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:25-30](), [src/infrastructure/storage/EmbeddingsManager.ts:55-60]()

## SandboxManagerImpl

The SandboxManagerImpl provides secure, isolated execution environments for running arbitrary code, particularly for direct tool-to-tool code execution. This component is critical for the meta-server's ability to enable efficient workflows where tools can directly invoke other tools through generated code.

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts](), [src/domain/interfaces/ISandboxManager.ts]()

### Architecture Overview

```mermaid
graph TD
    A[SandboxManagerImpl] --> B[Sandbox Pool]
    B --> C[Sandbox 1]
    B --> D[Sandbox 2]
    B --> E[Sandbox N]
    A --> F[Isolation Layer]
    F --> G[Process<br/>Isolation]
    F --> H[Resource<br/>Limits]
    A --> I[Security Manager]
    I --> J[Permission<br/>Checks]
    I --> K[Code Analysis]
    A --> L[Execution Engine]
    L --> M[Code Runner]
    L --> N[Output Capture]
```

The SandboxManagerImpl manages a pool of isolated execution environments with strict security controls and resource limitations to prevent malicious or runaway code execution.

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:1-300]()

### Sandbox Lifecycle

```mermaid
sequenceDiagram
    participant Client as Client
    participant SM as SandboxManager
    participant Pool as Sandbox Pool
    participant SB as Sandbox
    participant Proc as Process
    
    Client->>+SM: createSandbox(config)
    SM->>+Pool: Request sandbox
    Pool->>Pool: Check available
    alt Sandbox Available
        Pool-->>SM: Reuse existing
    else No Available
        Pool->>+SB: Initialize new
        SB->>+Proc: Spawn process
        Proc-->>-SB: Process ready
        SB-->>-Pool: Sandbox ready
        Pool-->>SM: New sandbox
    end
    Pool-->>-SM: Sandbox instance
    SM-->>-Client: Sandbox ID
    
    Client->>+SM: execute(id, code)
    SM->>+SB: Run code
    SB->>SB: Apply limits
    SB->>+Proc: Execute
    Proc-->>-SB: Output/Result
    SB-->>-SM: Execution result
    SM-->>-Client: Result
    
    Client->>+SM: destroySandbox(id)
    SM->>+SB: Cleanup
    SB->>+Proc: Terminate
    Proc-->>-SB: Exit
    SB-->>-SM: Destroyed
    SM->>Pool: Return to pool
    SM-->>-Client: Success
```

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:30-150]()

### Core Methods

#### createSandbox(config: SandboxConfig): Promise<string>

Creates a new isolated sandbox environment with specified configuration and returns a unique sandbox ID.

**Configuration Options:**

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| timeout | number | Maximum execution time in ms | 5000 |
| memoryLimit | number | Memory limit in MB | 128 |
| allowedModules | string[] | Allowed import modules | [] |
| language | string | Execution language | "javascript" |
| environment | Record<string, string> | Environment variables | {} |

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:25-60]()

#### execute(sandboxId: string, code: string, args?: any[]): Promise<ExecutionResult>

Executes code within a specified sandbox and returns the result along with any output or errors.

**Execution Flow:**

```mermaid
graph TD
    A[execute Request] --> B{Sandbox<br/>Exists?}
    B -->|No| C[Throw Error]
    B -->|Yes| D[Validate Code]
    D --> E{Code Safe?}
    E -->|No| F[Return<br/>Security Error]
    E -->|Yes| G[Prepare<br/>Environment]
    G --> H[Set Resource<br/>Limits]
    H --> I[Run Code]
    I --> J[Start Timer]
    J --> K{Execution<br/>Complete?}
    K -->|Timeout| L[Kill Process]
    K -->|Success| M[Capture Output]
    K -->|Error| N[Capture Error]
    L --> O[Return Timeout]
    M --> P[Format Result]
    N --> P
    P --> Q[Return Result]
```

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:80-180]()

#### destroySandbox(sandboxId: string): Promise<void>

Terminates and cleans up a sandbox environment, releasing all associated resources.

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:182-210]()

#### listSandboxes(): Promise<SandboxInfo[]>

Returns information about all currently active sandboxes:

```typescript
interface SandboxInfo {
  id: string;
  status: 'idle' | 'running' | 'terminated';
  uptime: number;
  executionCount: number;
  memoryUsage: number;
}
```

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:212-235]()

### Security Controls

The SandboxManagerImpl implements multiple layers of security to prevent malicious code execution:

```mermaid
graph TD
    A[Code Submission] --> B[Static Analysis]
    B --> C{Dangerous<br/>Patterns?}
    C -->|Yes| D[Reject]
    C -->|No| E[Import Check]
    E --> F{Modules<br/>Allowed?}
    F -->|No| D
    F -->|Yes| G[Capability Check]
    G --> H{Permissions<br/>OK?}
    H -->|No| D
    H -->|Yes| I[Execute in<br/>Sandbox]
    I --> J[Monitor Resources]
    J --> K{Limits<br/>Exceeded?}
    K -->|Yes| L[Terminate]
    K -->|No| M[Complete]
    
    style D fill:#ffcccc
    style L fill:#ffcccc
```

**Security Measures:**

1. **Static Code Analysis**: Scans for dangerous patterns (eval, fs access, network calls)
2. **Module Whitelisting**: Only allows explicitly permitted imports
3. **Resource Limits**: Enforces CPU, memory, and time constraints
4. **Process Isolation**: Runs code in separate processes with restricted permissions
5. **Output Sanitization**: Filters sensitive information from outputs

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:90-135]()

### Execution Result Structure

The `ExecutionResult` returned from code execution contains:

```typescript
interface ExecutionResult {
  success: boolean;
  output: any;
  stdout: string;
  stderr: string;
  executionTime: number;
  error?: {
    message: string;
    stack?: string;
    type: string;
  };
}
```

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:170-180](), [src/domain/interfaces/ISandboxManager.ts:35-50]()

### Resource Management

The SandboxManagerImpl maintains a pool of sandboxes to optimize resource utilization:

```mermaid
graph TD
    A[Sandbox Pool] --> B{Request<br/>Sandbox}
    B --> C{Available<br/>in Pool?}
    C -->|Yes| D[Return Existing]
    C -->|No| E{Pool Full?}
    E -->|Yes| F[Wait or Reject]
    E -->|No| G[Create New]
    G --> H[Add to Pool]
    H --> D
    
    I[Sandbox Done] --> J{Should<br/>Reuse?}
    J -->|Yes| K[Reset State]
    K --> L[Return to Pool]
    J -->|No| M[Destroy]
```

**Pool Configuration:**

- **Maximum Pool Size**: 10 sandboxes
- **Minimum Pool Size**: 2 sandboxes
- **Idle Timeout**: 60 seconds
- **Reuse Limit**: 100 executions per sandbox

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:40-75]()

## Component Integration

The infrastructure components work together to provide the meta-server's core functionality. The following diagram illustrates how these components interact:

```mermaid
graph TD
    A[Application Layer] --> B[ConnectionManager]
    A --> C[VectorStoreImpl]
    A --> D[EmbeddingsManager]
    A --> E[SandboxManagerImpl]
    
    B --> F[MCP Servers]
    B --> G[Tool Discovery]
    
    G --> D
    D --> H[Text to Vector]
    H --> C
    
    C --> I[Semantic Search]
    I --> J[Tool Selection]
    
    J --> E
    E --> K[Code Execution]
    K --> F
    
    style B fill:#e1f5ff
    style C fill:#e1f5ff
    style D fill:#e1f5ff
    style E fill:#e1f5ff
```

### Typical Workflow

```mermaid
sequenceDiagram
    participant App as Application
    participant CM as ConnectionManager
    participant EM as EmbeddingsManager
    participant VS as VectorStore
    participant SM as SandboxManager
    
    App->>+CM: connect(serverConfigs)
    CM-->>-App: Connections established
    
    App->>+CM: discoverTools()
    CM-->>-App: Tool schemas
    
    App->>+EM: embedBatch(descriptions)
    EM-->>-App: Vectors
    
    App->>+VS: add(vectors + metadata)
    VS-->>-App: Indexed
    
    Note over App,SM: User query arrives
    
    App->>+EM: embed(query)
    EM-->>-App: Query vector
    
    App->>+VS: search(queryVector, 5)
    VS-->>-App: Top 5 tools
    
    App->>+SM: createSandbox()
    SM-->>-App: Sandbox ID
    
    App->>+SM: execute(id, code)
    SM->>SM: Run in isolation
    SM-->>-App: Result
    
    App->>+SM: destroySandbox(id)
    SM-->>-App: Cleaned up
```

Sources: [src/infrastructure/connection/ConnectionManager.ts:1-250](), [src/infrastructure/storage/VectorStoreImpl.ts:1-200](), [src/infrastructure/storage/EmbeddingsManager.ts:1-180](), [src/infrastructure/sandbox/SandboxManagerImpl.ts:1-300]()

## Performance Considerations

The infrastructure layer implements several optimizations to ensure efficient operation:

### Connection Pooling

The ConnectionManager maintains persistent connections to MCP servers, avoiding the overhead of repeated connection establishment.

Sources: [src/infrastructure/connection/ConnectionManager.ts:15-25]()

### Embedding Caching

The EmbeddingsManager caches computed embeddings to avoid redundant API calls or model inference, significantly reducing latency for repeated queries.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:25-30]()

### Batch Processing

Both EmbeddingsManager and VectorStoreImpl support batch operations to reduce overhead when processing multiple items.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:82-135](), [src/infrastructure/storage/VectorStoreImpl.ts:30-55]()

### Sandbox Reuse

The SandboxManagerImpl pools and reuses sandbox environments to minimize the cost of process creation and initialization.

Sources: [src/infrastructure/sandbox/SandboxManagerImpl.ts:40-75]()

## Error Handling and Resilience

Each infrastructure component implements comprehensive error handling:

```mermaid
graph TD
    A[Operation] --> B{Try}
    B --> C[Execute]
    C --> D{Success?}
    D -->|Yes| E[Return Result]
    D -->|No| F[Catch Error]
    F --> G[Log Error]
    G --> H[Update Status]
    H --> I{Retryable?}
    I -->|Yes| J[Schedule Retry]
    I -->|No| K[Propagate Error]
    J --> B
    
    style F fill:#ffcccc
    style G fill:#ffcccc
    style K fill:#ffcccc
```

**Error Categories:**

1. **Connection Errors**: Network failures, server unavailability
2. **Validation Errors**: Invalid input, malformed data
3. **Resource Errors**: Memory exhaustion, timeout exceeded
4. **Security Errors**: Unauthorized access, dangerous code patterns
5. **Execution Errors**: Runtime exceptions, syntax errors

Sources: [src/infrastructure/connection/ConnectionManager.ts:50-75](), [src/infrastructure/sandbox/SandboxManagerImpl.ts:90-135]()

## Summary

The Infrastructure Layer provides the foundational technical components that enable the mcp-of-mcps meta-server to efficiently manage multiple MCP servers, perform intelligent tool discovery through semantic search, and execute code securely. The four core components—ConnectionManager, VectorStoreImpl, EmbeddingsManager, and SandboxManagerImpl—work in concert to deliver:

- **Robust Connection Management**: Reliable connections to multiple MCP servers with automatic discovery and health monitoring
- **Semantic Search**: Vector-based similarity search enabling natural language tool discovery
- **Efficient Embeddings**: Text-to-vector conversion with intelligent caching for optimal performance
- **Secure Execution**: Isolated sandbox environments with strict security controls for safe code execution

These infrastructure components implement well-defined interfaces from the domain layer, ensuring clean separation of concerns and maintainability. The architecture supports the meta-server's primary goals of reducing token costs, improving tool discovery, and enabling direct tool-to-tool communication through code execution.

Sources: [src/infrastructure/connection/ConnectionManager.ts](), [src/infrastructure/storage/VectorStoreImpl.ts](), [src/infrastructure/storage/EmbeddingsManager.ts](), [src/infrastructure/sandbox/SandboxManagerImpl.ts](), [src/domain/interfaces/IConnectionManager.ts](), [src/domain/interfaces/IVectorStore.ts](), [src/domain/interfaces/IEmbeddingsManager.ts](), [src/domain/interfaces/ISandboxManager.ts]()