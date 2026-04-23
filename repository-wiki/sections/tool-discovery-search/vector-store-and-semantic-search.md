# Vector Store and Semantic Search

The vector store and semantic search subsystem is a core component of `mcp-of-mcps` that enables intelligent, meaning-based discovery of tools across all registered MCP servers. Rather than relying on exact keyword matching, it converts tool descriptions into high-dimensional numerical vectors (embeddings) and uses cosine similarity to surface the most relevant tools for a given natural-language query. This allows an LLM agent or user to ask "what can help me read files?" and receive ranked results even if no tool description contains those exact words.

The subsystem is composed of two collaborating classes — `EmbeddingsManager` and `VectorStoreImpl` — backed by a well-defined `IVectorStore` interface, and is consumed by the `ToolCallHandler` to power the `semantic_search_tools` meta-tool exposed to MCP clients.

---

## Architecture Overview

The following diagram shows the high-level component relationships within the vector search subsystem and how it connects to the rest of the application.

```mermaid
graph TD
    A[ToolCallHandler] -->|search query| B[IVectorStore]
    B -->|implemented by| C[VectorStoreImpl]
    C -->|embed text| D[EmbeddingsManager]
    D -->|pipeline call| E[Xenova Transformers\nall-MiniLM-L6-v2]
    C -->|upsert / query| F[Vectra LocalIndex]
    C -->|metadata lookup| G[toolsMap\nIn-Memory Map]
    H[ServerRegistry] -->|servers map| C
```

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:1-20](../../../src/infrastructure/storage/VectorStoreImpl.ts#L1-L20), [src/infrastructure/storage/EmbeddingsManager.ts:1-10](../../../src/infrastructure/storage/EmbeddingsManager.ts#L1-L10), [src/application/handlers/ToolCallHandler.ts:1-25](../../../src/application/handlers/ToolCallHandler.ts#L1-L25)*

---

## Key Components

| Component | File | Responsibility |
|---|---|---|
| `EmbeddingsManager` | `src/infrastructure/storage/EmbeddingsManager.ts` | Loads the embedding model and converts text strings to float vectors |
| `VectorStoreImpl` | `src/infrastructure/storage/VectorStoreImpl.ts` | Manages the Vectra `LocalIndex`, stores tool metadata, and executes similarity queries |
| `IVectorStore` | `src/interfaces/IVectorStore.ts` | Contract/interface decoupling the application layer from the infrastructure implementation |
| `ToolCallHandler` | `src/application/handlers/ToolCallHandler.ts` | Application-layer handler that exposes semantic search as an MCP tool |
| `SearchResult` / `ToolWithMetadata` | `src/domain/types.ts` | Domain types representing indexed tools and ranked search results |

*Sources: [src/interfaces/IVectorStore.ts](../../../src/interfaces/IVectorStore.ts), [src/domain/types.ts:30-50](../../../src/domain/types.ts#L30-L50)*

---

## Embedding Model

### Model Selection

The `EmbeddingsManager` uses the `@xenova/transformers` library to run a local, in-process sentence embedding model. The model is hardcoded as `Xenova/all-MiniLM-L6-v2`, a compact but high-quality sentence transformer that produces 384-dimensional embeddings.

```typescript
private modelName: string = 'Xenova/all-MiniLM-L6-v2';
```

*Sources: [src/infrastructure/storage/EmbeddingsManager.ts:4](../../../src/infrastructure/storage/EmbeddingsManager.ts#L4)*

### Initialization

The model is lazy-loaded on the first call to `initialize()`. Subsequent calls are no-ops due to an `initialized` guard flag. The `pipeline` factory from `@xenova/transformers` is used with the `'feature-extraction'` task type.

```typescript
async initialize(): Promise<void> {
  if (this.initialized) return;
  this.embedder = await pipeline('feature-extraction', this.modelName);
  this.initialized = true;
}
```

*Sources: [src/infrastructure/storage/EmbeddingsManager.ts:14-24](../../../src/infrastructure/storage/EmbeddingsManager.ts#L14-L24)*

### Embedding Generation

Individual texts are embedded using mean pooling with L2 normalization (`normalize: true`). The raw `Float32Array` output from the model is converted to a standard JavaScript `number[]` array before being returned.

```typescript
const output = await this.embedder(text, {
  pooling: 'mean',
  normalize: true,
});
const embedding = Array.from(output.data as Float32Array);
```

*Sources: [src/infrastructure/storage/EmbeddingsManager.ts:33-44](../../../src/infrastructure/storage/EmbeddingsManager.ts#L33-L44)*

A `embedBatch` helper iterates over an array of texts sequentially, calling `embed` for each one.

*Sources: [src/infrastructure/storage/EmbeddingsManager.ts:50-58](../../../src/infrastructure/storage/EmbeddingsManager.ts#L50-L58)*

---

## Vector Store Implementation

### Storage Backend

`VectorStoreImpl` wraps the `vectra` library's `LocalIndex`, which provides a file-system-backed approximate nearest-neighbour index. The index path is resolved relative to the compiled output directory so it is always placed at the project root regardless of the current working directory:

```typescript
this.indexPath = path.resolve(__dirname, '..', '..', '..', indexPath);
this.index = new LocalIndex(this.indexPath);
```

The default path resolves to `.vector-index` at the project root.

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:24-27](../../../src/infrastructure/storage/VectorStoreImpl.ts#L24-L27)*

### In-Memory Metadata Map

In addition to the on-disk Vectra index (which stores only the vector and a small metadata blob), `VectorStoreImpl` maintains a `toolsMap: Map<string, ToolWithMetadata>` in memory. This map stores the full `Tool` object (including the input schema) keyed by the composite ID `"serverName/toolName"`. This two-tier design keeps the vector index lean while enabling full tool metadata retrieval after a search.

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:16](../../../src/infrastructure/storage/VectorStoreImpl.ts#L16), [src/domain/types.ts:37-43](../../../src/domain/types.ts#L37-L43)*

### Initialization Sequence

```mermaid
sequenceDiagram
    participant Caller
    participant VectorStoreImpl
    participant EmbeddingsManager
    participant LocalIndex

    Caller->>+VectorStoreImpl: initialize()
    VectorStoreImpl->>+EmbeddingsManager: initialize()
    EmbeddingsManager-->>-VectorStoreImpl: model ready
    VectorStoreImpl->>+LocalIndex: createIndex({version:1, deleteIfExists:true})
    LocalIndex-->>-VectorStoreImpl: index created
    VectorStoreImpl-->>-Caller: initialized
```

The `deleteIfExists: true` flag means the index is always rebuilt from scratch on startup, ensuring consistency with the live set of registered servers.

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:34-47](../../../src/infrastructure/storage/VectorStoreImpl.ts#L34-L47)*

---

## Indexing Tools

### Bulk Indexing

`indexTools(servers: Map<string, ServerInfo>)` iterates over every server and every tool in the registry. For each tool it:

1. Uses `tool.description` as the text to embed, falling back to `tool.name` if no description is present.
2. Calls `EmbeddingsManager.embed()` to produce the vector.
3. Constructs a composite ID: `"serverName/toolName"`.
4. Stores a `ToolWithMetadata` record in `toolsMap`.
5. Calls `LocalIndex.upsertItem()` with the vector and a lightweight metadata blob.

```typescript
const id = `${serverName}/${tool.name}`;
this.toolsMap.set(id, { serverName, toolName: tool.title || tool.name, description, tool });
await this.index.upsertItem({ id, vector: embedding, metadata: { serverName, toolName: tool.name, description } });
```

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:55-85](../../../src/infrastructure/storage/VectorStoreImpl.ts#L55-L85)*

### Incremental Re-indexing

`reindexServer(serverName, serverInfo)` supports updating a single server's tools without rebuilding the entire index. It first deletes all existing entries for that server from both `toolsMap` and the `LocalIndex`, then re-indexes the new tool set.

```mermaid
graph TD
    A[reindexServer called] --> B[Iterate toolsMap]
    B --> C{serverName\nmatches?}
    C -->|Yes| D[deleteItem from\nLocalIndex]
    D --> E[Delete from\ntoolsMap]
    C -->|No| F[Skip]
    E --> G[Index new\ntools loop]
    F --> G
    G --> H[embed description]
    H --> I[upsertItem to\nLocalIndex]
    I --> J[Update toolsMap]
```

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:89-115](../../../src/infrastructure/storage/VectorStoreImpl.ts#L89-L115)*

---

## Semantic Search

### Search Flow

The `search(query, topK)` method is the primary consumer-facing operation:

1. Embeds the natural-language `query` string using `EmbeddingsManager.embed()`.
2. Passes the query vector to `LocalIndex.queryItems(vector, topK)`, which returns up to `topK` nearest neighbours with cosine similarity scores.
3. Maps each result back to the full `SearchResult` object by looking up the composite ID in `toolsMap`.

```mermaid
sequenceDiagram
    participant Client
    participant VectorStoreImpl
    participant EmbeddingsManager
    participant LocalIndex
    participant toolsMap

    Client->>+VectorStoreImpl: search(query, topK)
    VectorStoreImpl->>+EmbeddingsManager: embed(query)
    EmbeddingsManager-->>-VectorStoreImpl: queryVector[]
    VectorStoreImpl->>+LocalIndex: queryItems(queryVector, topK)
    LocalIndex-->>-VectorStoreImpl: [{item.id, score}, ...]
    loop for each result
        VectorStoreImpl->>+toolsMap: get(item.id)
        toolsMap-->>-VectorStoreImpl: ToolWithMetadata
    end
    VectorStoreImpl-->>-Client: SearchResult[]
```

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:96-122](../../../src/infrastructure/storage/VectorStoreImpl.ts#L96-L122)*

### SearchResult Type

The `SearchResult` interface extends `ToolWithMetadata` with a numeric `score` field representing cosine similarity (higher is more relevant).

| Field | Type | Description |
|---|---|---|
| `serverName` | `string` | Name of the MCP server that owns the tool |
| `toolName` | `string` | Display name of the tool (`title` if available, else `name`) |
| `description` | `string` | Text that was embedded (description or name fallback) |
| `tool` | `Tool` | Full MCP SDK `Tool` object including input schema |
| `score` | `number` | Cosine similarity score from the vector index |

*Sources: [src/domain/types.ts:45-50](../../../src/domain/types.ts#L45-L50), [src/domain/types.ts:37-43](../../../src/domain/types.ts#L37-L43)*

---

## IVectorStore Interface

The `IVectorStore` interface decouples the application layer from the concrete `VectorStoreImpl`, enabling mocking in tests or swapping the backend without touching the `ToolCallHandler`.

```typescript
export interface IVectorStore {
  initialize(): Promise<void>;
  indexTools(servers: Map<string, ServerInfo>): Promise<void>;
  search(query: string, topK: number): Promise<SearchResult[]>;
  reindexServer(serverName: string, serverInfo: ServerInfo): Promise<void>;
  getStats(): { totalTools: number; };
}
```

*Sources: [src/interfaces/IVectorStore.ts](../../../src/interfaces/IVectorStore.ts)*

---

## Integration with ToolCallHandler

The `ToolCallHandler` receives the `IVectorStore` via constructor injection and exposes semantic search to MCP clients through the `handleSemanticSearch` method. This method:

- Validates that `query` is a string.
- Calls `vectorStore.search(query, limit)` with a default `limit` of `5`.
- Formats results into a JSON array including `serverName`, `toolName`, `description`, `similarityScore` (rounded to 3 decimal places), and `fullPath` (`"serverName/toolName"`).

```typescript
const formattedResults = results.map(r => ({
  serverName: r.serverName,
  toolName: r.toolName,
  description: r.description,
  similarityScore: r.score.toFixed(3),
  fullPath: `${r.serverName}/${r.toolName}`
}));
```

*Sources: [src/application/handlers/ToolCallHandler.ts:72-100](../../../src/application/handlers/ToolCallHandler.ts#L72-L100)*

---

## Statistics

`VectorStoreImpl.getStats()` returns a lightweight object for observability:

| Field | Type | Description |
|---|---|---|
| `totalTools` | `number` | Number of tools currently held in `toolsMap` |

*Sources: [src/infrastructure/storage/VectorStoreImpl.ts:119-123](../../../src/infrastructure/storage/VectorStoreImpl.ts#L119-L123)*

---

## Summary

The vector store and semantic search subsystem provides `mcp-of-mcps` with a fully local, dependency-free semantic search capability over all tools registered across connected MCP servers. The `EmbeddingsManager` handles model lifecycle and text-to-vector conversion using the compact `all-MiniLM-L6-v2` model, while `VectorStoreImpl` orchestrates indexing and querying via the Vectra `LocalIndex` and an in-memory metadata map. The `IVectorStore` interface enforces a clean boundary between the infrastructure and application layers, and the `ToolCallHandler` exposes the capability as a first-class MCP tool. Together, these components allow agents to discover the right tool across a heterogeneous registry of servers using natural-language queries rather than exact-match lookups.