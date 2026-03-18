# Semantic Search & Vector Embeddings

MCP of MCPs implements a sophisticated semantic search system to enable intelligent tool discovery across multiple MCP servers. By converting tool descriptions into vector embeddings and storing them in a vector database, the system allows AI agents to find relevant tools using natural language queries rather than exact keyword matching. This approach significantly improves tool discovery accuracy and reduces token usage by loading only the most relevant tool schemas.

The semantic search implementation leverages the Xenova Transformers library for generating embeddings and the Vectra vector database for efficient similarity search. When an AI agent queries for tools, the system converts the query into a vector representation, searches for the most similar tool embeddings, and returns ranked results based on cosine similarity scores.

## Architecture Overview

The semantic search system is built on three core components that work together to provide efficient vector-based tool discovery:

```mermaid
graph TD
    A[Tool Metadata] --> B[EmbeddingsManager]
    B --> C[Generate Embeddings]
    C --> D[Xenova Transformers]
    D --> E[Vector Embeddings]
    E --> F[VectorStoreImpl]
    F --> G[Vectra Database]
    H[Search Query] --> I[Query Embedding]
    I --> D
    I --> F
    F --> J[Similarity Search]
    J --> K[Ranked Results]
```

The architecture separates concerns between embedding generation (EmbeddingsManager), vector storage and retrieval (VectorStoreImpl), and the underlying vector database (Vectra). This modular design allows for flexibility in swapping implementations while maintaining a consistent interface.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts](), [src/infrastructure/storage/VectorStoreImpl.ts]()

## Embeddings Manager

The `EmbeddingsManager` class is responsible for generating vector embeddings from text using the Xenova Transformers library. It implements a singleton pattern to ensure efficient resource usage by loading the embedding model only once.

### Initialization and Model Loading

```mermaid
graph TD
    A[First getInstance Call] --> B{Instance Exists?}
    B -->|No| C[Create New Instance]
    C --> D[Load Transformers]
    D --> E[pipeline function]
    E --> F[feature-extraction]
    F --> G[Model: all-MiniLM-L6-v2]
    G --> H[pooling: mean]
    H --> I[normalize: true]
    I --> J[Ready for Use]
    B -->|Yes| K[Return Existing]
    K --> J
```

The embeddings manager uses a lazy initialization pattern where the transformer pipeline is loaded on first use. The system is configured with the `Xenova/all-MiniLM-L6-v2` model, which generates 384-dimensional embeddings optimized for semantic similarity tasks.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:1-50]()

### Key Configuration

| Parameter | Value | Description |
|-----------|-------|-------------|
| Model | `Xenova/all-MiniLM-L6-v2` | Sentence transformer model for embedding generation |
| Pooling | `mean` | Mean pooling strategy for token embeddings |
| Normalize | `true` | L2 normalization of output vectors |
| Dimensions | 384 | Output vector dimensionality |

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:30-40]()

### Embedding Generation Process

```typescript
async generateEmbedding(text: string): Promise<number[]> {
  const pipeline = await this.getPipeline();
  const result = await pipeline(text, { pooling: 'mean', normalize: true });
  return Array.from(result.data);
}
```

The `generateEmbedding` method processes input text through the following steps:

1. **Pipeline Retrieval**: Obtains the initialized transformer pipeline
2. **Text Processing**: Tokenizes and encodes the input text
3. **Feature Extraction**: Generates contextualized token embeddings
4. **Pooling**: Applies mean pooling across all token embeddings
5. **Normalization**: L2-normalizes the resulting vector for cosine similarity compatibility
6. **Conversion**: Transforms the tensor output into a JavaScript number array

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:42-48]()

## Vector Store Implementation

The `VectorStoreImpl` class provides the interface between the application logic and the Vectra vector database. It handles initialization, indexing, and similarity search operations.

### Vector Store Interface

```typescript
interface IVectorStore {
  initialize(): Promise<void>;
  addItems(items: VectorItem[]): Promise<void>;
  search(query: string, limit?: number): Promise<SearchResult[]>;
}
```

The interface defines three core operations that any vector store implementation must support, enabling flexibility to swap different vector database backends.

Sources: [src/domain/interfaces/IVectorStore.ts:1-20]()

### Data Model

```mermaid
graph TD
    A[VectorItem] --> B[id: string]
    A --> C[metadata: object]
    A --> D[vector: number array]
    E[SearchResult] --> F[id: string]
    E --> G[metadata: object]
    E --> H[score: number]
    I[Tool Metadata] --> J[serverName: string]
    I --> K[toolName: string]
    I --> L[description: string]
    I --> M[inputSchema: object]
```

Sources: [src/domain/types.ts:1-50](), [src/domain/interfaces/IVectorStore.ts:1-20]()

#### VectorItem Structure

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier for the vector (format: `{serverName}:{toolName}`) |
| `metadata` | object | Associated tool metadata including server name, tool name, and description |
| `vector` | number[] | 384-dimensional embedding vector |

#### SearchResult Structure

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Identifier of the matched item |
| `metadata` | object | Original metadata of the matched tool |
| `score` | number | Cosine similarity score (0-1, higher is better) |

Sources: [src/domain/types.ts](), [src/domain/interfaces/IVectorStore.ts]()

### Initialization Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant VS as VectorStoreImpl
    participant EM as EmbeddingsManager
    participant VD as Vectra Database
    
    App->>+VS: initialize()
    VS->>+EM: getInstance()
    EM-->>-VS: EmbeddingsManager
    VS->>VS: Set embeddingsManager
    VS->>+VD: new LocalIndex()
    VD-->>-VS: Index instance
    VS->>+VD: createIndex()
    VD-->>-VS: Index created
    VS-->>-App: Initialization complete
```

During initialization, the VectorStoreImpl:

1. Obtains the singleton EmbeddingsManager instance
2. Creates a new LocalIndex with Vectra pointing to the storage directory
3. Initializes the index structure for storing vectors
4. Prepares the system for adding items and performing searches

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:1-50]()

### Adding Items to the Vector Store

```mermaid
sequenceDiagram
    participant TS as ToolDiscoveryService
    participant VS as VectorStoreImpl
    participant EM as EmbeddingsManager
    participant VD as Vectra Database
    
    TS->>+VS: addItems(vectorItems)
    loop For each VectorItem
        VS->>VS: Extract id and metadata
        VS->>VS: Prepare Vectra item
        VS->>+VD: upsertItem(item)
        VD-->>-VS: Item stored
    end
    VS-->>-TS: Items added
```

The `addItems` method processes tool metadata and stores it in the vector database. Each item includes:

- **ID**: Composite key of server and tool name
- **Vector**: Pre-generated embedding from tool description
- **Metadata**: Complete tool information including schema

The method uses upsert operations to ensure idempotency, allowing re-indexing without creating duplicates.

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:50-100]()

## Semantic Search Algorithm

The core search functionality implements a vector similarity search with configurable result limits and score thresholding.

### Search Flow

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant TDS as ToolDiscoveryService
    participant VS as VectorStoreImpl
    participant EM as EmbeddingsManager
    participant VD as Vectra Database
    
    Agent->>+TDS: searchTools(query, limit)
    TDS->>+VS: search(query, limit)
    VS->>+EM: generateEmbedding(query)
    EM->>EM: Tokenize query
    EM->>EM: Generate embeddings
    EM->>EM: Apply pooling
    EM->>EM: Normalize vector
    EM-->>-VS: Query vector
    VS->>+VD: queryItems(vector, limit)
    VD->>VD: Compute cosine similarity
    VD->>VD: Rank by score
    VD->>VD: Apply limit
    VD-->>-VS: Ranked results
    VS->>VS: Map to SearchResult
    VS-->>-TDS: SearchResult array
    TDS-->>-Agent: Relevant tools
```

The search process consists of several key steps:

1. **Query Embedding**: Convert the natural language query into a 384-dimensional vector
2. **Vector Search**: Compare query vector against all stored tool vectors using cosine similarity
3. **Ranking**: Sort results by similarity score in descending order
4. **Filtering**: Apply limit to return top N most relevant results
5. **Result Mapping**: Transform Vectra results into application-specific SearchResult format

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:100-150](), [src/application/services/ToolDiscoveryService.ts:50-100]()

### Similarity Scoring

The system uses **cosine similarity** as the distance metric for comparing vectors. Cosine similarity measures the angle between two vectors, producing scores between -1 and 1, where:

- **1.0**: Identical semantic meaning
- **0.5-0.9**: High relevance
- **0.3-0.5**: Moderate relevance
- **< 0.3**: Low relevance

```mermaid
graph TD
    A[Query Vector Q] --> C[Dot Product]
    B[Tool Vector T] --> C
    C --> D[Q · T]
    E[Magnitude Q] --> F[Product of Magnitudes]
    G[Magnitude T] --> F
    F --> H[norm Q × norm T]
    D --> I[Cosine Similarity]
    H --> I
    I --> J[Score: -1 to 1]
```

Since the embeddings are L2-normalized during generation, cosine similarity is efficiently computed as a simple dot product between query and stored vectors.

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:30-50]()

### Search Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | required | Natural language search query |
| `limit` | number | 10 | Maximum number of results to return |

Sources: [src/domain/interfaces/IVectorStore.ts:15-20]()

## Tool Discovery Integration

The semantic search system integrates with the broader tool discovery service to enable intelligent tool selection for AI agents.

```mermaid
graph TD
    A[MCP Servers] --> B[Tool Registration]
    B --> C[Extract Descriptions]
    C --> D[Generate Embeddings]
    D --> E[VectorStore]
    F[Agent Query] --> G[Search Tools]
    G --> E
    E --> H[Top K Results]
    H --> I[Load Schemas]
    I --> J[Return to Agent]
```

The ToolDiscoveryService orchestrates the entire workflow:

1. **Registration**: Tools from multiple MCP servers are registered with their metadata
2. **Indexing**: Tool descriptions are converted to embeddings and stored
3. **Discovery**: Agent queries trigger semantic search
4. **Schema Loading**: Only relevant tool schemas are loaded based on search results
5. **Execution**: Agent receives focused tool set for task completion

This selective loading approach dramatically reduces token usage compared to loading all available tools upfront.

Sources: [src/application/services/ToolDiscoveryService.ts](), [README.md:50-100]()

## Example Search Scenarios

### Example 1: File Operations Query

**Query**: "read contents of a file"

**Search Process**:
1. Query embedded to 384-dimensional vector
2. Compared against all tool embeddings
3. Top matches returned with scores

**Expected Results**:

| Rank | Tool | Server | Score | Reason |
|------|------|--------|-------|--------|
| 1 | `read_file` | filesystem | 0.89 | Direct semantic match for file reading |
| 2 | `read_multiple_files` | filesystem | 0.82 | Related batch reading operation |
| 3 | `get_file_info` | filesystem | 0.65 | File operations context |

Sources: [README.md:100-150]()

### Example 2: Database Query

**Query**: "search for records in database"

**Search Process**:
The embedding captures semantic concepts like "search", "query", "records", and "database", matching against tool descriptions that mention similar operations.

**Expected Results**:

| Rank | Tool | Server | Score | Reason |
|------|------|--------|-------|--------|
| 1 | `query_database` | database | 0.91 | Exact semantic alignment |
| 2 | `search_records` | database | 0.88 | Synonym matching (search/query) |
| 3 | `list_tables` | database | 0.58 | Related database context |

Sources: [README.md:150-200]()

### Example 3: Web Fetching

**Query**: "download webpage content"

This query demonstrates the system's ability to understand intent beyond exact keyword matching:

| Rank | Tool | Server | Score | Reason |
|------|------|--------|-------|--------|
| 1 | `fetch_url` | web | 0.87 | Semantic match for web retrieval |
| 2 | `http_get` | web | 0.84 | Protocol-specific equivalent |
| 3 | `scrape_page` | web | 0.76 | Related web content extraction |

Sources: [README.md:200-250]()

## Performance Characteristics

### Embedding Generation

- **Model Loading**: One-time initialization (~2-3 seconds)
- **Per-Query Embedding**: ~50-100ms for typical queries
- **Batch Processing**: Linear scaling with number of tools

### Vector Search

- **Search Latency**: ~10-50ms for databases up to 10,000 tools
- **Memory Usage**: ~1.5KB per tool (384 floats × 4 bytes)
- **Scalability**: Vectra LocalIndex performs well for up to 100K items

Sources: [src/infrastructure/storage/EmbeddingsManager.ts](), [src/infrastructure/storage/VectorStoreImpl.ts]()

### Optimization Strategies

```mermaid
graph TD
    A[Optimization Strategy] --> B[Singleton Pattern]
    A --> C[Vector Normalization]
    A --> D[Lazy Loading]
    A --> E[Local Indexing]
    B --> F[Single Model Instance]
    C --> G[Efficient Similarity]
    D --> H[Fast Startup]
    E --> I[No Network Latency]
```

The implementation employs several optimization techniques:

1. **Singleton Pattern**: EmbeddingsManager ensures only one model instance is loaded
2. **Normalized Vectors**: Pre-normalized embeddings enable fast dot-product similarity
3. **Lazy Initialization**: Transformer pipeline loads only when first needed
4. **Local Storage**: Vectra uses local filesystem, eliminating network overhead

Sources: [src/infrastructure/storage/EmbeddingsManager.ts:1-30]()

## Implementation Details

### Class Structure

```typescript
export class VectorStoreImpl implements IVectorStore {
  private index: LocalIndex | null = null;
  private embeddingsManager: EmbeddingsManager | null = null;

  async initialize(): Promise<void> {
    this.embeddingsManager = await EmbeddingsManager.getInstance();
    this.index = new LocalIndex(vectorStorePath);
    await this.index.createIndex();
  }

  async addItems(items: VectorItem[]): Promise<void> {
    for (const item of items) {
      await this.index.upsertItem({
        id: item.id,
        vector: item.vector,
        metadata: item.metadata
      });
    }
  }

  async search(query: string, limit: number = 10): Promise<SearchResult[]> {
    const queryVector = await this.embeddingsManager.generateEmbedding(query);
    const results = await this.index.queryItems(queryVector, limit);
    return results.map(r => ({
      id: r.id,
      metadata: r.metadata,
      score: r.score
    }));
  }
}
```

The implementation maintains minimal state (index and embeddings manager) and delegates complex operations to specialized components.

Sources: [src/infrastructure/storage/VectorStoreImpl.ts:1-150]()

### Error Handling

The system implements defensive error handling at multiple levels:

- **Model Loading Failures**: Graceful degradation if transformers fail to load
- **Embedding Generation Errors**: Validation of input text and error propagation
- **Index Initialization**: Ensures directory exists before creating Vectra index
- **Search Errors**: Returns empty results rather than throwing exceptions

Sources: [src/infrastructure/storage/VectorStoreImpl.ts](), [src/infrastructure/storage/EmbeddingsManager.ts]()

## Summary

The semantic search and vector embeddings system in MCP of MCPs provides intelligent tool discovery through state-of-the-art NLP techniques. By converting tool descriptions into dense vector representations and leveraging cosine similarity search, the system enables AI agents to find relevant tools using natural language queries rather than exact matches.

The architecture separates concerns between embedding generation (EmbeddingsManager with Xenova Transformers), vector storage (VectorStoreImpl), and the underlying database (Vectra), creating a maintainable and flexible system. The use of the all-MiniLM-L6-v2 model provides a good balance between embedding quality and computational efficiency, while L2 normalization enables fast similarity computations.

This semantic search capability is fundamental to the meta-server's value proposition: reducing token usage and improving agent efficiency by loading only the most relevant tool schemas for each task.

Sources: [README.md](), [src/infrastructure/storage/VectorStoreImpl.ts](), [src/infrastructure/storage/EmbeddingsManager.ts](), [src/application/services/ToolDiscoveryService.ts]()