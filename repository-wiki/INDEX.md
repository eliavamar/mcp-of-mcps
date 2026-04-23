# MCP-of-MCPs Wiki

Generated from commit `854421f58cfc5e802774f7bcf62f1e9e44847b1a`.

## Overview & Architecture

| Page | Importance | Relevant Source Files |
|------|------------|----------------------|
| [Project Overview and Architecture](sections/overview-architecture/project-overview-and-architecture.md) | high | `src/presentation/McpOfMcps.ts`, `src/config/AppFactory.ts`, `src/index.ts`, `src/domain/types.ts`, `package.json`, `docs/mcp-of-mcps.png` |
| [Domain Types and Interface Contracts](sections/overview-architecture/domain-types-and-interface-contracts.md) | high | `src/domain/types.ts`, `src/interfaces/IServerRegistry.ts`, `src/interfaces/IConnectionManager.ts`, `src/interfaces/IVectorStore.ts`, `src/interfaces/ISandboxManager.ts`, `src/interfaces/IToolDatabase.ts`, `src/interfaces/IToolsParser.ts` |

## Configuration & Startup

| Page | Importance | Relevant Source Files |
|------|------------|----------------------|
| [Configuration Loading and Application Bootstrap](sections/configuration-startup/configuration-loading-and-application-bootstrap.md) | high | `src/config/ConfigLoader.ts`, `src/config/AppFactory.ts`, `src/index.ts`, `src/presentation/McpOfMcps.ts`, `package.json`, `tsconfig.json` |

## Server Registry & Connection Management

| Page | Importance | Relevant Source Files |
|------|------------|----------------------|
| [Server Registry and Connection Lifecycle](sections/server-registry-connection-management/server-registry-and-connection-lifecycle.md) | high | `src/application/services/ServerRegistryService.ts`, `src/infrastructure/connection/ConnectionManager.ts`, `src/interfaces/IServerRegistry.ts`, `src/interfaces/IConnectionManager.ts`, `src/domain/types.ts`, `src/presentation/McpOfMcps.ts` |

## Tool Discovery & Search

| Page | Importance | Relevant Source Files |
|------|------------|----------------------|
| [Vector Store and Semantic Search](sections/tool-discovery-search/vector-store-and-semantic-search.md) | high | `src/infrastructure/storage/VectorStoreImpl.ts`, `src/infrastructure/storage/EmbeddingsManager.ts`, `src/interfaces/IVectorStore.ts`, `src/domain/types.ts`, `src/application/handlers/ToolCallHandler.ts` |
| [Tool Database and Persistence](sections/tool-discovery-search/tool-database-and-persistence.md) | medium | `src/infrastructure/database/serversToolDatabaseImpl.ts`, `src/interfaces/IToolDatabase.ts`, `src/domain/types.ts`, `src/application/services/ServerRegistryService.ts`, `src/infrastructure/sandbox/SandboxManagerImpl.ts` |

## Tool Execution & Presentation

| Page | Importance | Relevant Source Files |
|------|------------|----------------------|
| [Tool Call Handling and Validation](sections/tool-execution-presentation/tool-call-handling-and-validation.md) | high | `src/application/handlers/ToolCallHandler.ts`, `src/application/validators/ArgsValidator.ts`, `src/application/services/ToolsParserService.ts`, `src/interfaces/IToolsParser.ts`, `src/presentation/prompts/PromptDefinitions.ts`, `src/presentation/McpOfMcps.ts` |
| [Sandboxed Code Execution](sections/tool-execution-presentation/sandboxed-code-execution.md) | high | `src/infrastructure/sandbox/SandboxManagerImpl.ts`, `src/interfaces/ISandboxManager.ts`, `src/utils.ts`, `src/domain/types.ts`, `src/application/handlers/ToolCallHandler.ts`, `src/infrastructure/database/serversToolDatabaseImpl.ts` |
