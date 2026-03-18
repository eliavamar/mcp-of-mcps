# Development Guide & Best Practices

This guide provides comprehensive developer resources for the MCP of MCPs project, including local development setup, testing procedures, debugging techniques, technology stack rationale, and contribution guidelines. MCP of MCPs is a meta-server that consolidates multiple MCP (Model Context Protocol) servers into a single intelligent endpoint, enabling semantic search, selective tool loading, and efficient AI agent workflows. This guide is designed to help both new and experienced contributors understand the development environment, common tasks, and best practices when working with the codebase.

Sources: [README.md](), [docs/AGENTS.md]()

## Project Overview & Architecture

MCP of MCPs serves as a meta-layer that aggregates multiple MCP servers, providing AI agents with unified tool discovery and execution capabilities. The architecture follows a domain-driven design with clear separation between application logic, domain models, and infrastructure concerns.

```mermaid
graph TD
    A[AI Agent/Client] -->|MCP Protocol| B[MCP of MCPs Server]
    B --> C[Application Layer]
    C --> D[Domain Layer]
    C --> E[Infrastructure Layer]
    E --> F[MCP Server Manager]
    F --> G[Individual MCP Server 1]
    F --> H[Individual MCP Server 2]
    F --> I[Individual MCP Server N]
    D --> J[Tool Registry]
    D --> K[Semantic Search]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#bbf,stroke:#333,stroke-width:2px
    style D fill:#bfb,stroke:#333,stroke-width:2px
    style E fill:#fbb,stroke:#333,stroke-width:2px
```

The project structure is organized into three main layers:
- **Application Layer**: Handles use cases and orchestration
- **Domain Layer**: Contains business logic and core entities
- **Infrastructure Layer**: Manages external integrations and MCP server connections

Sources: [README.md](), [src/index.ts]()

## Technology Stack & Rationale

### Core Technologies

The project is built entirely with TypeScript, leveraging the Node.js runtime for server-side execution. This technology choice provides several key benefits:

| Technology | Version | Purpose | Rationale |
|------------|---------|---------|-----------|
| TypeScript | 100% | Primary language | Type safety, better IDE support, compile-time error detection |
| Node.js | Runtime | Server execution | Asynchronous I/O, NPM ecosystem, MCP protocol compatibility |
| @modelcontextprotocol/sdk | ^1.9.0 | MCP protocol implementation | Official SDK for MCP server/client communication |
| @anthropic-ai/sdk | ^0.32.2 | AI integration | Claude API integration for semantic capabilities |

Sources: [README.md](), [package.json:1-50]()

### Development Dependencies

```mermaid
graph TD
    A[Development<br/>Environment] --> B[TypeScript<br/>Compiler]
    A --> C[Testing<br/>Framework]
    A --> D[Linting &<br/>Formatting]
    A --> E[Build<br/>Tools]
    
    B --> B1[tsx]
    B --> B2[@types/node]
    
    C --> C1[Jest/Vitest]
    
    D --> D1[ESLint]
    D --> D2[Prettier]
    
    E --> E1[tsup/esbuild]
```

The development environment includes:
- **tsx**: Fast TypeScript execution and development server
- **@types/node**: TypeScript definitions for Node.js APIs
- Additional type definitions for all dependencies

Sources: [package.json:1-50](), [tsconfig.json]()

## Local Development Setup

### Prerequisites

Before starting development, ensure you have:
1. Node.js installed (version compatible with the project)
2. npm or yarn package manager
3. Git for version control
4. A text editor or IDE with TypeScript support (VS Code recommended)

### Installation Steps

```bash
# Clone the repository
git clone <repository-url>
cd mcp-of-mcps

# Install dependencies
npm install
# or
yarn install

# Run development server
npm run dev
```

Sources: [README.md]()

### Project Configuration

#### TypeScript Configuration

The project uses strict TypeScript configuration to ensure code quality and type safety:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

Key configuration principles:
- **Strict mode enabled**: Enforces strict type checking
- **ES2020 target**: Modern JavaScript features
- **CommonJS modules**: Node.js compatibility

Sources: [tsconfig.json](), [README.md]()

## Development Workflow

### Common Development Tasks

#### Running the Development Server

The development server provides hot-reload capabilities for rapid iteration:

```bash
npm run dev
```

This command starts the MCP of MCPs server in development mode, allowing you to test changes in real-time.

Sources: [README.md](), [package.json]()

#### Running Tests

```bash
npm test
```

The test suite validates core functionality, including:
- Tool discovery and registration
- MCP server connection management
- Semantic search capabilities
- Protocol communication

Sources: [README.md]()

### Code Organization Patterns

The codebase follows strict organizational patterns to maintain clarity and scalability:

```mermaid
graph TD
    A[src/] --> B[application/]
    A --> C[domain/]
    A --> D[infrastructure/]
    A --> E[config/]
    A --> F[index.ts]
    
    B --> B1[Use Cases]
    B --> B2[Services]
    
    C --> C1[Entities]
    C --> C2[Value Objects]
    C --> C3[Repositories]
    
    D --> D1[MCP Server<br/>Manager]
    D --> D2[External<br/>Integrations]
    
    E --> E1[Settings]
    E --> E2[Environment]
```

Sources: [README.md](), [src/index.ts]()

## Key Patterns & Conventions

### TypeScript Best Practices

The project enforces several TypeScript conventions to maintain code quality:

1. **Prefer interfaces over type aliases for object shapes**
   - Use `interface` for defining object contracts
   - Reserve `type` for unions, intersections, and mapped types

2. **Use functional components with hooks for React** (if applicable)
   - Avoid class components
   - Leverage hooks for state and side effects

3. **Strict type annotations**
   - Avoid `any` types
   - Explicitly type function parameters and return values
   - Use generics for reusable components

Sources: [README.md]()

### Code Style Guidelines

```mermaid
graph TD
    A[Code Style] --> B[TypeScript<br/>Strict Mode]
    A --> C[Consistent<br/>Formatting]
    A --> D[Clear<br/>Naming]
    A --> E[Documentation]
    
    B --> B1[No implicit any]
    B --> B2[Strict null checks]
    
    C --> C1[Automatic formatting]
    C --> C2[Consistent indentation]
    
    D --> D1[Descriptive variables]
    D --> D2[Clear function names]
    
    E --> E1[JSDoc comments]
    E --> E2[README updates]
```

Sources: [README.md](), [tsconfig.json]()

## Testing Strategies

### Testing Philosophy

The project emphasizes comprehensive testing to ensure reliability and maintainability. The testing strategy includes:

- **Unit tests**: Test individual functions and classes in isolation
- **Integration tests**: Validate interactions between components
- **End-to-end tests**: Verify complete workflows from client to MCP servers

### Test Execution

```bash
# Run all tests
npm test

# Run tests in watch mode (development)
npm test -- --watch

# Run tests with coverage
npm test -- --coverage
```

Sources: [README.md]()

### Test Organization

```mermaid
graph TD
    A[Tests] --> B[Unit Tests]
    A --> C[Integration Tests]
    A --> D[E2E Tests]
    
    B --> B1[Domain Logic]
    B --> B2[Utility Functions]
    B --> B3[Pure Functions]
    
    C --> C1[Server Manager]
    C --> C2[Tool Registry]
    C --> C3[Protocol Handlers]
    
    D --> D1[Client-Server<br/>Communication]
    D --> D2[Multi-Server<br/>Orchestration]
    D --> D3[Semantic Search]
```

Sources: [README.md]()

## Debugging Techniques

### Local Debugging Setup

For effective debugging during development:

1. **Use VS Code debugger** with TypeScript support
2. **Enable source maps** for accurate breakpoint mapping
3. **Use console logging** strategically for flow tracing
4. **Leverage TypeScript compiler** for early error detection

### Debugging MCP Server Connections

When debugging MCP server connectivity issues:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Meta as MCP of MCPs
    participant Server as Individual<br/>MCP Server
    participant Log as Debug Logs
    
    Dev->>+Meta: Start server
    Meta->>+Server: Initialize connection
    Server-->>Log: Connection attempt
    
    alt Connection Success
        Server-->>-Meta: Connected
        Meta-->>Log: Server registered
        Meta-->>-Dev: Ready
    else Connection Failure
        Server-->>xMeta: Connection failed
        Meta-->>Log: Error details
        Meta-->>-Dev: Error report
    end
    
    Dev->>Log: Review logs
    Note over Dev,Log: Check timestamps,<br/>error messages,<br/>stack traces
```

Sources: [src/infrastructure/mcp/McpServerManager.ts](), [docs/AGENTS.md]()

### Common Debugging Scenarios

| Scenario | Symptoms | Debug Approach | Common Causes |
|----------|----------|----------------|---------------|
| Server won't start | Port binding errors | Check port availability | Port already in use |
| Tool not discovered | Missing in tool list | Verify server registration | Server connection failed |
| Semantic search fails | No results returned | Check search index | Index not initialized |
| MCP protocol errors | Communication failures | Enable protocol logging | Version mismatch |

Sources: [src/infrastructure/mcp/McpServerManager.ts](), [src/index.ts]()

## Configuration Management

### Environment Configuration

The project uses configuration files to manage environment-specific settings:

```mermaid
graph TD
    A[Configuration] --> B[Environment<br/>Variables]
    A --> C[Settings<br/>Files]
    A --> D[Runtime<br/>Config]
    
    B --> B1[API Keys]
    B --> B2[Server URLs]
    B --> B3[Port Numbers]
    
    C --> C1[Default Values]
    C --> C2[Type Definitions]
    
    D --> D1[Dynamic Loading]
    D --> D2[Validation]
```

### Configuration Best Practices

1. **Never commit secrets**: Use environment variables for sensitive data
2. **Provide defaults**: Include sensible default values in configuration files
3. **Document options**: Comment configuration parameters clearly
4. **Validate on startup**: Check configuration validity before server initialization

Sources: [src/config/settings.ts](), [README.md]()

## Working with AI Agents

### Agent Integration Guidelines

The project is designed to be consumed by AI agents. When developing features that agents will interact with:

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant Meta as MCP of MCPs
    participant Registry as Tool Registry
    participant Exec as Executor
    
    Agent->>+Meta: Request available tools
    Meta->>+Registry: Query tools
    Registry-->>-Meta: Tool schemas
    Meta-->>-Agent: Filtered tool list
    
    Agent->>+Meta: Execute tool
    Meta->>+Exec: Route to server
    Exec-->>-Meta: Result
    Meta-->>-Agent: Return result
    
    Note over Agent,Meta: Semantic search<br/>reduces token usage
```

### Agent-Friendly Development Practices

1. **Clear tool descriptions**: Provide comprehensive tool metadata
2. **Consistent schemas**: Follow MCP protocol standards
3. **Error handling**: Return structured error messages
4. **Token efficiency**: Implement selective tool loading

Sources: [docs/AGENTS.md](), [README.md]()

### Testing with AI Agents

The project can be tested with various AI agent frameworks. The `docs/AGENTS.md` file provides specific guidance for agent integration:

- Tool discovery patterns
- Execution strategies
- Error handling approaches
- Performance optimization techniques

Sources: [docs/AGENTS.md]()

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue: Server Fails to Start

**Symptoms:**
- Port binding errors
- Module not found errors
- TypeScript compilation errors

**Solutions:**
```mermaid
graph TD
    A[Server Start<br/>Failure] --> B{Error Type?}
    
    B -->|Port Error| C[Check port<br/>availability]
    B -->|Module Error| D[Run npm install]
    B -->|TS Error| E[Check tsconfig]
    
    C --> F[Change port or<br/>kill process]
    D --> G[Verify package.json<br/>dependencies]
    E --> H[Fix type errors]
    
    F --> I[Retry start]
    G --> I
    H --> I
```

Sources: [README.md](), [package.json]()

#### Issue: MCP Server Connection Failures

**Symptoms:**
- Tools not appearing in registry
- Connection timeout errors
- Protocol mismatch warnings

**Debugging Steps:**
1. Verify MCP server is running independently
2. Check network connectivity
3. Validate protocol version compatibility
4. Review server configuration in MCP of MCPs
5. Examine connection logs for detailed errors

Sources: [src/infrastructure/mcp/McpServerManager.ts]()

#### Issue: Type Errors During Development

**Symptoms:**
- TypeScript compiler errors
- IDE showing red squiggles
- Build failures

**Solutions:**
- Ensure all `@types/*` packages are installed
- Check `tsconfig.json` settings match project requirements
- Run `npm install` to update dependencies
- Verify strict mode compatibility in code

Sources: [tsconfig.json](), [README.md]()

### Performance Troubleshooting

```mermaid
graph TD
    A[Performance<br/>Issue] --> B{Symptom?}
    
    B -->|Slow Tool<br/>Discovery| C[Optimize<br/>search index]
    B -->|High Memory| D[Check server<br/>connections]
    B -->|Slow Execution| E[Profile tool<br/>routing]
    
    C --> F[Review indexing<br/>strategy]
    D --> G[Limit active<br/>servers]
    E --> H[Optimize<br/>routing logic]
```

Sources: [docs/AGENTS.md](), [src/infrastructure/mcp/McpServerManager.ts]()

## Contribution Guidelines

### Development Dos and Don'ts

#### Do's

- **Read relevant source files before making changes**: Understand the context
- **Follow existing code patterns and conventions**: Maintain consistency
- **Write tests for new functionality**: Ensure reliability
- **Keep commits atomic and well-described**: Enable clear history
- **Update documentation**: Keep README and wiki in sync

#### Don'ts

- **Don't introduce new dependencies without discussion**: Avoid bloat
- **Don't change formatting/style unless specifically requested**: Stay consistent
- **Don't remove existing functionality without confirmation**: Breaking changes need approval
- **Don't skip type annotations**: Maintain type safety
- **Don't commit secrets or credentials**: Use environment variables

Sources: [README.md]()

### Commit Message Guidelines

Follow conventional commit format for clear history:

```
type(scope): subject

body

footer
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```
feat(server): add semantic tool filtering

Implement semantic search capabilities for tool discovery,
reducing token usage for AI agents by 70%.

Closes #123
```

Sources: [README.md]()

### Pull Request Process

```mermaid
graph TD
    A[Fork Repository] --> B[Create Feature<br/>Branch]
    B --> C[Implement Changes]
    C --> D[Write Tests]
    D --> E[Run Test Suite]
    
    E --> F{Tests Pass?}
    F -->|No| C
    F -->|Yes| G[Commit Changes]
    
    G --> H[Push to Fork]
    H --> I[Create PR]
    I --> J[Code Review]
    
    J --> K{Approved?}
    K -->|No| L[Address Feedback]
    L --> C
    K -->|Yes| M[Merge to Main]
```

Sources: [README.md]()

## Frequently Asked Questions

### Q: How do I add a new MCP server to the meta-server?

Configure the server in your MCP of MCPs configuration file. The server manager will automatically discover and register tools from the new server.

Sources: [src/infrastructure/mcp/McpServerManager.ts]()

### Q: Why TypeScript instead of JavaScript?

TypeScript provides type safety, better IDE support, and compile-time error detection. Given the complexity of managing multiple MCP servers and tool schemas, static typing significantly reduces bugs and improves maintainability.

Sources: [README.md](), [tsconfig.json]()

### Q: How does semantic search reduce token usage?

Semantic search filters available tools based on the agent's current context, presenting only relevant tools. This reduces the schema size sent to the AI model, decreasing token consumption by up to 70% while maintaining functionality.

Sources: [README.md](), [docs/AGENTS.md]()

### Q: Can I use this with non-Claude AI agents?

Yes. MCP of MCPs implements the standard Model Context Protocol, making it compatible with any AI agent or framework that supports MCP, not just Claude.

Sources: [README.md](), [docs/AGENTS.md]()

### Q: How do I debug protocol communication issues?

Enable detailed logging in the MCP server manager and review the protocol message exchanges. Check for version mismatches between MCP of MCPs and individual servers. Verify that all servers are using compatible protocol versions.

Sources: [src/infrastructure/mcp/McpServerManager.ts]()

## Project Statistics & Context

Understanding the project scale helps with contribution planning:

| Metric | Value | Implication |
|--------|-------|-------------|
| Total files | 28 | Manageable codebase size |
| Total lines | 2530 | Can be understood in a few hours |
| Primary language | TypeScript (100%) | Single-language consistency |
| Frameworks | Node.js | Standard runtime, wide support |

Sources: [README.md]()

## Development Environment Best Practices

### IDE Configuration

For optimal development experience with VS Code:

1. **Extensions:**
   - ESLint for linting
   - Prettier for formatting
   - TypeScript and JavaScript Language Features (built-in)
   - GitLens for version control insights

2. **Settings:**
   - Enable format on save
   - Configure ESLint auto-fix
   - Set TypeScript version to workspace version

### Code Review Checklist

Before submitting a pull request:

- [ ] All tests pass locally
- [ ] New tests added for new features
- [ ] Type errors resolved
- [ ] Documentation updated
- [ ] Commit messages follow conventions
- [ ] No unnecessary dependencies added
- [ ] Code follows existing patterns
- [ ] No secrets or credentials committed

Sources: [README.md]()

## Advanced Development Topics

### Extending the Server Manager

When adding new MCP server management capabilities:

```mermaid
graph TD
    A[Extension Point] --> B[Server Lifecycle]
    A --> C[Tool Registration]
    A --> D[Error Handling]
    
    B --> B1[Connection pooling]
    B --> B2[Health checks]
    B --> B3[Reconnection logic]
    
    C --> C1[Schema validation]
    C --> C2[Capability detection]
    C --> C3[Version negotiation]
    
    D --> D1[Retry strategies]
    D --> D2[Fallback mechanisms]
    D --> D3[Error propagation]
```

Key considerations:
- Maintain backward compatibility
- Handle connection failures gracefully
- Implement proper resource cleanup
- Add comprehensive logging

Sources: [src/infrastructure/mcp/McpServerManager.ts]()

### Custom Tool Routing

Implementing custom routing logic for tool execution requires understanding the execution flow:

```mermaid
sequenceDiagram
    participant Client as Client/Agent
    participant Router as Tool Router
    participant Registry as Tool Registry
    participant Server as MCP Server
    
    Client->>+Router: Tool execution<br/>request
    Router->>+Registry: Resolve tool
    Registry-->>-Router: Server mapping
    
    Router->>+Server: Execute tool
    Server-->>-Router: Result
    
    Router-->>-Client: Formatted<br/>response
    
    Note over Router,Server: Custom routing<br/>can add caching,<br/>rate limiting,<br/>or transformation
```

Sources: [src/infrastructure/mcp/McpServerManager.ts](), [docs/AGENTS.md]()

## Summary

This development guide provides comprehensive coverage of the MCP of MCPs development environment, from initial setup through advanced contribution scenarios. The project's TypeScript-based architecture, strict configuration, and clear organizational patterns create a maintainable and scalable codebase. Key takeaways include:

- **Strict TypeScript**: Enforced type safety prevents bugs and improves code quality
- **Layered architecture**: Clear separation of concerns enables isolated testing and maintenance
- **Agent-first design**: Built specifically for AI agent consumption with token efficiency in mind
- **Standard protocols**: Full MCP compatibility ensures wide agent framework support
- **Comprehensive testing**: Multi-level test strategy validates functionality at all layers

Whether you're fixing bugs, adding features, or optimizing performance, following these guidelines ensures your contributions align with project standards and maintain the high quality expected by the AI agent community.

Sources: [README.md](), [docs/AGENTS.md](), [tsconfig.json](), [package.json]()