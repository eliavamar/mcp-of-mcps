# Four Meta-Tools Explained

## Introduction

MCP of MCPs exposes four core meta-tools that enable AI agents to efficiently discover, explore, and execute tools from multiple MCP servers through a unified interface. These meta-tools are designed to work together as a cohesive workflow that dramatically reduces token consumption while maximizing tool discovery and execution capabilities. Instead of loading hundreds of tool schemas upfront (which can consume 50,000+ tokens), agents can semantically search for relevant tools, get lightweight overviews, selectively load only needed schemas, and even execute code directly between tools without intermediate LLM calls.

This page provides a comprehensive explanation of each meta-tool, including their architecture, usage patterns, token savings analysis, and workflow examples showing how they integrate to create an efficient agent execution environment.

Sources: [README.md](), [docs/AGENTS.md]()

## Overview of the Four Meta-Tools

The MCP of MCPs system provides four distinct meta-tools that form a hierarchical discovery and execution workflow:

| Meta-Tool | Purpose | Primary Use Case | Token Impact |
|-----------|---------|------------------|--------------|
| `semantic_search_tools` | Semantic tool discovery using natural language queries | Find relevant tools across all servers without loading schemas | Minimal - returns only tool names and descriptions |
| `get_mcps_servers_overview` | Lightweight server catalog | Understand available MCP servers and their capabilities | Very low - server metadata only |
| `get_tools_overview` | Selective schema loading | Load detailed tool schemas only for specific tools/servers | Medium - loads only requested schemas |
| `run_functions_code` | Direct code execution between tools | Execute multiple tool calls in a single request without LLM intermediation | High savings - eliminates intermediate LLM calls |

Sources: [README.md](), [docs/AGENTS.md]()

## Workflow Architecture

The four meta-tools are designed to work together in a progressive workflow that optimizes token usage while maintaining comprehensive tool access:

```mermaid
graph TD
    A[Agent Receives Task] --> B{Need Tool<br/>Discovery?}
    B -->|Yes| C[semantic_search_tools]
    B -->|Know Server| D[get_mcps_servers_overview]
    C --> E{Need Detailed<br/>Schema?}
    D --> E
    E -->|Yes| F[get_tools_overview]
    E -->|No, Execute| G[Direct Tool Call]
    F --> H{Complex<br/>Workflow?}
    H -->|Yes| I[run_functions_code]
    H -->|No| G
    I --> J[Result]
    G --> J
```

This workflow enables agents to start with minimal token overhead and progressively load more detailed information only as needed.

Sources: [README.md](), [docs/AGENTS.md]()

## Meta-Tool #1: semantic_search_tools

### Purpose and Architecture

The `semantic_search_tools` meta-tool enables AI agents to discover relevant tools using natural language queries without needing to load full tool schemas. It uses semantic embeddings to match the agent's intent with tool descriptions across all connected MCP servers.

Sources: [README.md](), [docs/AGENTS.md]()

### Implementation Details

The semantic search functionality is implemented through the `SemanticSearchService` which manages tool embeddings and performs similarity searches:

```mermaid
graph TD
    A[Agent Query] --> B[SemanticSearchService]
    B --> C[Generate Query<br/>Embedding]
    C --> D[Calculate Similarity<br/>Scores]
    D --> E[Rank Results]
    E --> F[Filter by<br/>Threshold]
    F --> G[Return Top K<br/>Results]
```

The service maintains an in-memory vector store of all available tools and their descriptions, updated whenever MCP servers are added or refreshed.

Sources: [src/domain/services/SemanticSearchService.ts](), [src/application/handlers/ToolCallHandler.ts]()

### Tool Schema

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| query | string | Yes | Natural language description of desired functionality |
| topK | number | No | Number of results to return (default: 10) |
| threshold | number | No | Minimum similarity score (0-1, default: 0.7) |
| serverFilter | string[] | No | Limit search to specific MCP servers |

**Return Format:**
```json
{
  "results": [
    {
      "toolName": "string",
      "serverName": "string",
      "description": "string",
      "similarityScore": 0.95
    }
  ]
}
```

Sources: [src/application/handlers/ToolCallHandler.ts](), [docs/AGENTS.md]()

### Usage Examples

**Example 1: Finding File Operations**
```
Query: "I need to read and write files to disk"
Returns:
- filesystem_read_file (filesystem server, score: 0.92)
- filesystem_write_file (filesystem server, score: 0.91)
- filesystem_list_directory (filesystem server, score: 0.78)
```

**Example 2: Database Operations**
```
Query: "execute SQL queries on a database"
Returns:
- postgres_query (database server, score: 0.94)
- sqlite_execute (database server, score: 0.89)
```

Sources: [docs/AGENTS.md]()

### Token Savings Analysis

Semantic search provides dramatic token savings compared to loading all tool schemas:

- **Traditional approach:** Load all 50 tool schemas = ~50,000 tokens
- **Semantic search:** Query + 10 results with descriptions = ~500 tokens
- **Savings:** 99% reduction in initial discovery phase

Sources: [README.md](), [docs/AGENTS.md]()

## Meta-Tool #2: get_mcps_servers_overview

### Purpose and Architecture

The `get_mcps_servers_overview` meta-tool provides a lightweight catalog of all connected MCP servers, including their metadata, health status, and available tool counts. This enables agents to understand the landscape of available capabilities without loading detailed schemas.

Sources: [README.md](), [docs/AGENTS.md]()

### Implementation Details

This meta-tool is handled by the `ToolCallHandler` which interfaces with the `MCPServerManager` to retrieve server metadata:

```mermaid
graph TD
    A[Agent Request] --> B[ToolCallHandler]
    B --> C[MCPServerManager]
    C --> D[Query Server<br/>Registry]
    D --> E[Collect Metadata]
    E --> F[Check Health<br/>Status]
    F --> G[Count Available<br/>Tools]
    G --> H[Format Response]
    H --> I[Return Overview]
```

The `MCPServerManager` maintains an up-to-date registry of all connected servers with their connection status and capabilities.

Sources: [src/application/handlers/ToolCallHandler.ts](), [src/infrastructure/mcp/MCPServerManager.ts]()

### Tool Schema

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| includeHealth | boolean | No | Include health check status (default: true) |
| includeToolCount | boolean | No | Include tool counts per server (default: true) |

**Return Format:**
```json
{
  "servers": [
    {
      "name": "string",
      "description": "string",
      "status": "connected|disconnected|error",
      "toolCount": 15,
      "metadata": {
        "version": "string",
        "capabilities": ["tools", "prompts", "resources"]
      }
    }
  ],
  "totalServers": 5,
  "totalTools": 73
}
```

Sources: [src/application/handlers/ToolCallHandler.ts](), [src/infrastructure/mcp/MCPServerManager.ts]()

### Usage Examples

**Example: Getting Server Overview**
```json
{
  "servers": [
    {
      "name": "filesystem",
      "description": "File system operations",
      "status": "connected",
      "toolCount": 12,
      "metadata": {
        "version": "1.0.0",
        "capabilities": ["tools"]
      }
    },
    {
      "name": "database",
      "description": "Database query tools",
      "status": "connected",
      "toolCount": 8
    }
  ],
  "totalServers": 2,
  "totalTools": 20
}
```

Sources: [docs/AGENTS.md]()

### Token Savings Analysis

Server overview provides minimal token consumption:

- **Server overview:** ~100-200 tokens for 10 servers
- **Alternative (loading all schemas):** ~50,000 tokens
- **Use case:** Quick capability assessment before deciding which servers to explore

Sources: [README.md]()

## Meta-Tool #3: get_tools_overview

### Purpose and Architecture

The `get_tools_overview` meta-tool enables selective schema loading, allowing agents to request detailed tool schemas only for specific tools or servers they intend to use. This is the critical bridge between discovery and execution.

Sources: [README.md](), [docs/AGENTS.md]()

### Implementation Details

The tool overview handler retrieves and formats tool schemas from the underlying MCP servers:

```mermaid
graph TD
    A[Agent Request] --> B[ToolCallHandler]
    B --> C{Request Type}
    C -->|By Server| D[Get All Tools<br/>from Server]
    C -->|By Tool Names| E[Get Specific<br/>Tool Schemas]
    C -->|All Tools| F[Get All Tools<br/>All Servers]
    D --> G[MCPServerManager]
    E --> G
    F --> G
    G --> H[Retrieve Schemas]
    H --> I[Format with<br/>Input Schema]
    I --> J[Return Tool<br/>Definitions]
```

The handler supports flexible filtering to minimize schema loading overhead.

Sources: [src/application/handlers/ToolCallHandler.ts](), [src/infrastructure/mcp/MCPServerManager.ts]()

### Tool Schema

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| serverNames | string[] | No | Load tools only from specified servers |
| toolNames | string[] | No | Load only specified tool schemas |
| includeInputSchema | boolean | No | Include detailed input schemas (default: true) |
| includeExamples | boolean | No | Include usage examples if available (default: false) |

**Return Format:**
```json
{
  "tools": [
    {
      "name": "string",
      "serverName": "string",
      "description": "string",
      "inputSchema": {
        "type": "object",
        "properties": {},
        "required": []
      }
    }
  ]
}
```

Sources: [src/application/handlers/ToolCallHandler.ts](), [src/domain/models/Tool.ts]()

### Usage Examples

**Example 1: Load Specific Tools After Semantic Search**
```json
{
  "toolNames": ["filesystem_read_file", "filesystem_write_file"]
}
```

**Example 2: Load All Tools from One Server**
```json
{
  "serverNames": ["filesystem"]
}
```

**Example 3: Load Minimal Schemas (No Examples)**
```json
{
  "toolNames": ["postgres_query"],
  "includeExamples": false
}
```

Sources: [docs/AGENTS.md]()

### Token Savings Analysis

Selective schema loading provides significant savings:

- **Load 3 specific tools:** ~3,000 tokens
- **Load all 50 tools:** ~50,000 tokens
- **Savings:** 94% reduction when loading only needed schemas
- **Workflow:** semantic_search_tools → get_tools_overview (only relevant tools) → execute

Sources: [README.md](), [docs/AGENTS.md]()

## Meta-Tool #4: run_functions_code

### Purpose and Architecture

The `run_functions_code` meta-tool is the most powerful feature of MCP of MCPs. It enables agents to execute Python code that directly calls multiple tools in sequence or parallel without returning to the LLM between each call. This eliminates the token overhead of intermediate LLM reasoning steps.

Sources: [README.md](), [docs/AGENTS.md]()

### Implementation Details

The function executor runs sandboxed Python code with access to all available MCP tools:

```mermaid
graph TD
    A[Agent Submits<br/>Python Code] --> B[FunctionExecutor]
    B --> C[Validate Code<br/>Safety]
    C --> D[Create Execution<br/>Context]
    D --> E[Inject Tool<br/>Functions]
    E --> F[Execute Code]
    F --> G{Tool Call}
    G -->|Yes| H[Call MCP Tool]
    H --> I{More Calls?}
    I -->|Yes| G
    I -->|No| J[Return Results]
    J --> K[Agent Receives<br/>Final Output]
```

The executor provides a secure sandbox with access to tool functions but restricted filesystem and network access.

Sources: [src/application/handlers/FunctionExecutor.ts](), [src/application/handlers/ToolCallHandler.ts]()

### Tool Schema

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| code | string | Yes | Python code to execute (must include tools import) |
| timeout | number | No | Execution timeout in seconds (default: 30) |
| returnFormat | string | No | "json" or "text" (default: "json") |

**Available in Code Context:**
- `tools`: Object containing all available MCP tool functions
- `print()`: Output results (captured and returned)
- Standard Python libraries (restricted for security)

**Return Format:**
```json
{
  "success": true,
  "result": "any",
  "executionTime": 1234,
  "toolCallsMade": 5
}
```

Sources: [src/application/handlers/FunctionExecutor.ts](), [docs/AGENTS.md]()

### Usage Examples

**Example 1: Sequential File Operations**
```python
# Read file, process, write result
content = tools.filesystem_read_file(path="/data/input.txt")
processed = content.upper()
result = tools.filesystem_write_file(
    path="/data/output.txt",
    content=processed
)
print(f"Processed {len(content)} characters")
```

**Example 2: Data Pipeline**
```python
# Query database, process, send notification
rows = tools.postgres_query(
    query="SELECT * FROM users WHERE active=true"
)
active_count = len(rows)
tools.slack_send_message(
    channel="#reports",
    message=f"Active users: {active_count}"
)
print(f"Sent notification for {active_count} users")
```

**Example 3: Parallel Operations**
```python
# Execute multiple independent operations
from concurrent.futures import ThreadPoolExecutor

def process_file(filename):
    return tools.filesystem_read_file(path=filename)

files = ["/data/file1.txt", "/data/file2.txt", "/data/file3.txt"]
with ThreadPoolExecutor() as executor:
    results = list(executor.map(process_file, files))

print(f"Processed {len(results)} files")
```

Sources: [docs/AGENTS.md]()

### Token Savings Analysis

Direct code execution provides the most dramatic token savings:

**Traditional Approach (5 tool calls with LLM intermediation):**
1. LLM decides first tool call: 1,000 tokens
2. Tool result back to LLM: 500 tokens
3. LLM decides second tool call: 1,000 tokens
4. Tool result back to LLM: 500 tokens
5. (Repeat 3 more times)
6. **Total: ~10,000 tokens**

**With run_functions_code:**
1. LLM writes Python code: 1,500 tokens
2. Code executes all 5 tools directly
3. Final result back to LLM: 500 tokens
4. **Total: ~2,000 tokens**

**Savings: 80% reduction** for multi-step workflows

Sources: [README.md](), [docs/AGENTS.md]()

### Security Considerations

The function executor implements several security measures:

- Sandboxed execution environment
- Limited access to system resources
- Timeout enforcement
- No network access (except through approved tools)
- No filesystem access (except through filesystem tools)
- Code validation before execution

Sources: [src/application/handlers/FunctionExecutor.ts]()

## Integrated Workflow Examples

### Workflow 1: Discovery to Execution

This sequence diagram shows how an agent uses all four meta-tools in a typical workflow:

```mermaid
sequenceDiagram
    participant Agent
    participant MCP as MCP of MCPs
    participant Server1 as Filesystem Server
    participant Server2 as Database Server

    Agent->>+MCP: semantic_search_tools("process files and store in database")
    MCP-->>-Agent: [filesystem_read_file, filesystem_write_file, postgres_insert]
    
    Agent->>+MCP: get_tools_overview(toolNames: ["filesystem_read_file", "postgres_insert"])
    MCP->>+Server1: get_tool_schema("filesystem_read_file")
    Server1-->>-MCP: schema details
    MCP->>+Server2: get_tool_schema("postgres_insert")
    Server2-->>-MCP: schema details
    MCP-->>-Agent: full tool schemas
    
    Agent->>+MCP: run_functions_code(code: "read file + insert to DB")
    MCP->>+Server1: filesystem_read_file("/data/input.csv")
    Server1-->>-MCP: file contents
    MCP->>+Server2: postgres_insert(table="data", rows=parsed_csv)
    Server2-->>-MCP: insert result
    MCP-->>-Agent: execution complete (2 tool calls made)
```

This workflow demonstrates:
1. **Discovery:** Finding relevant tools semantically
2. **Schema Loading:** Getting only needed tool details
3. **Execution:** Running multiple tools without LLM intermediation

Sources: [docs/AGENTS.md]()

### Workflow 2: Server Exploration

When an agent knows which server to use but not which specific tools:

```mermaid
graph TD
    A[Agent Task:<br/>Use Filesystem] --> B[get_mcps_servers_overview]
    B --> C{Filesystem<br/>Server Found?}
    C -->|Yes| D[get_tools_overview<br/>serverNames: filesystem]
    C -->|No| E[semantic_search_tools]
    D --> F[Review Available<br/>Tools]
    F --> G{Simple or<br/>Complex?}
    G -->|Simple| H[Direct Tool Call]
    G -->|Complex| I[run_functions_code]
```

Sources: [docs/AGENTS.md]()

### Workflow 3: Complex Multi-Server Pipeline

An advanced example using run_functions_code to orchestrate operations across multiple servers:

```python
# Executed via run_functions_code
# Pipeline: Read config → Query DB → Process → Write results → Notify

# Step 1: Read configuration
config = tools.filesystem_read_file(path="/config/pipeline.json")
import json
settings = json.loads(config)

# Step 2: Query database
query = f"SELECT * FROM {settings['table']} WHERE status='pending'"
records = tools.postgres_query(query=query)

# Step 3: Process each record
processed_count = 0
for record in records:
    # Process business logic here
    processed_count += 1
    tools.postgres_update(
        table=settings['table'],
        id=record['id'],
        values={'status': 'processed'}
    )

# Step 4: Write summary
summary = f"Processed {processed_count} records at {datetime.now()}"
tools.filesystem_write_file(
    path="/logs/pipeline.log",
    content=summary,
    append=True
)

# Step 5: Send notification
tools.slack_send_message(
    channel=settings['notification_channel'],
    message=summary
)

print(f"Pipeline complete: {processed_count} records processed")
```

This single `run_functions_code` call orchestrates 5+ tool calls across 3 different MCP servers without any LLM intermediation.

Sources: [docs/AGENTS.md]()

## Token Savings Summary

The following table summarizes token savings across different workflow patterns:

| Workflow Pattern | Traditional Tokens | MCP of MCPs Tokens | Savings |
|------------------|-------------------|--------------------|---------|
| Initial Discovery (50 tools) | 50,000 | 500 | 99% |
| Selective Loading (5 tools) | 50,000 | 5,000 | 90% |
| Simple Execution (1 tool) | 2,000 | 2,000 | 0% |
| Sequential Workflow (5 tools) | 10,000 | 2,000 | 80% |
| Complex Pipeline (10+ tools) | 20,000 | 3,000 | 85% |
| **Full Workflow (Discovery + Execution)** | **60,000** | **7,500** | **87.5%** |

The most significant savings come from:
1. Avoiding upfront schema loading through semantic search
2. Loading only needed schemas selectively
3. Eliminating LLM intermediation with direct code execution

Sources: [README.md](), [docs/AGENTS.md]()

## Best Practices for Agents

### When to Use Each Meta-Tool

```mermaid
graph TD
    A[Start Task] --> B{Know Exact<br/>Tool Name?}
    B -->|Yes| C[get_tools_overview<br/>specific tools]
    B -->|No| D{Know Which<br/>Server?}
    D -->|Yes| E[get_mcps_servers_overview<br/>then get_tools_overview]
    D -->|No| F[semantic_search_tools]
    F --> G[get_tools_overview<br/>for top results]
    C --> H{Single Tool<br/>or Workflow?}
    E --> H
    G --> H
    H -->|Single| I[Direct Tool Call]
    H -->|Workflow| J[run_functions_code]
```

**Decision Guidelines:**

1. **Use semantic_search_tools when:**
   - Starting a new task without knowing available tools
   - Exploring capabilities across multiple servers
   - Need broad discovery with minimal token cost

2. **Use get_mcps_servers_overview when:**
   - Need to understand server landscape
   - Checking server health/availability
   - Deciding which server to explore

3. **Use get_tools_overview when:**
   - Found relevant tools (via search or server overview)
   - Need detailed schemas for execution
   - Want to load only specific tools

4. **Use run_functions_code when:**
   - Need to call 2+ tools in sequence
   - Have conditional logic between tool calls
   - Want to process/transform data between calls
   - Need parallel tool execution
   - Want to minimize total token usage

Sources: [docs/AGENTS.md]()

### Common Anti-Patterns to Avoid

**Anti-Pattern 1: Loading All Schemas Upfront**
```
❌ get_tools_overview() // Loads everything
✅ semantic_search_tools(query) → get_tools_overview(specific tools)
```

**Anti-Pattern 2: Sequential Single Tool Calls**
```
❌ call tool1 → LLM → call tool2 → LLM → call tool3
✅ run_functions_code(tool1(); tool2(); tool3())
```

**Anti-Pattern 3: Skipping Semantic Search**
```
❌ get_mcps_servers_overview → try random tools
✅ semantic_search_tools → get_tools_overview → execute
```

Sources: [docs/AGENTS.md]()

## Performance Characteristics

### Latency Considerations

| Meta-Tool | Typical Latency | Scaling Factor |
|-----------|----------------|----------------|
| semantic_search_tools | 50-200ms | O(n) where n = total tools |
| get_mcps_servers_overview | 10-50ms | O(s) where s = server count |
| get_tools_overview | 100-500ms | O(t × s) where t = tools requested |
| run_functions_code | 500ms-30s | Depends on code complexity |

**Optimization Tips:**
- Cache tool schemas after first load
- Use serverFilter in semantic_search_tools to reduce search space
- Set appropriate topK limits (don't request more results than needed)
- Set reasonable timeout for run_functions_code based on expected operations

Sources: [src/domain/services/SemanticSearchService.ts](), [src/application/handlers/FunctionExecutor.ts]()

### Memory and Resource Usage

The MCP of MCPs maintains:
- **Embedding cache:** All tool descriptions vectorized (~10MB for 1000 tools)
- **Schema cache:** Loaded tool schemas in memory (~100KB per tool)
- **Execution context:** Isolated Python environments for run_functions_code

Resource scaling:
- Linear with number of tools for semantic search
- Constant overhead per MCP server connection
- Isolated memory per run_functions_code execution (cleaned up after)

Sources: [src/domain/services/SemanticSearchService.ts](), [src/infrastructure/mcp/MCPServerManager.ts]()

## Error Handling and Edge Cases

### Semantic Search Edge Cases

| Scenario | Behavior | Solution |
|----------|----------|----------|
| No results above threshold | Returns empty array | Lower threshold or rephrase query |
| Query too generic | Many low-score results | Be more specific in query |
| Tool not indexed | Won't appear in results | Refresh server or use get_tools_overview |

Sources: [src/domain/services/SemanticSearchService.ts]()

### Code Execution Edge Cases

| Scenario | Behavior | Solution |
|----------|----------|----------|
| Code timeout | Execution halted, partial results returned | Increase timeout or optimize code |
| Tool call fails | Exception raised in code | Use try/except in Python code |
| Invalid Python syntax | Validation error before execution | Check syntax |
| Import restricted module | Security error | Use only allowed imports |

Sources: [src/application/handlers/FunctionExecutor.ts]()

### Server Connection Issues

When an MCP server is disconnected:
- `semantic_search_tools`: Excludes tools from that server
- `get_mcps_servers_overview`: Shows status as "disconnected"
- `get_tools_overview`: Returns error if server-specific tools requested
- `run_functions_code`: Tool calls to that server will fail within code

Sources: [src/infrastructure/mcp/MCPServerManager.ts]()

## Conclusion

The four meta-tools provided by MCP of MCPs create a comprehensive and efficient workflow for AI agents to discover, explore, and execute tools across multiple MCP servers. By combining semantic search for discovery, selective schema loading for efficiency, server overviews for context, and direct code execution for complex workflows, agents can achieve 80-99% token savings compared to traditional approaches while maintaining full access to all available capabilities.

The key to maximizing efficiency is understanding when to use each tool:
- Start with **semantic_search_tools** for discovery
- Use **get_mcps_servers_overview** for server context
- Load schemas with **get_tools_overview** only when needed
- Execute complex workflows with **run_functions_code** to eliminate LLM intermediation

These meta-tools transform the challenge of managing dozens of MCP servers and hundreds of tools into a streamlined, token-efficient workflow that scales with your infrastructure.

Sources: [README.md](), [docs/AGENTS.md]()