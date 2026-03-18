# Setup & Configuration

This guide provides comprehensive instructions for installing, configuring, and testing MCP of MCPs (Model Context Protocol of MCPs), a meta-server that merges multiple MCP servers into a single intelligent endpoint. MCP of MCPs enables semantic search across tools, selective schema loading, and direct code execution between tools, significantly reducing token usage and improving AI agent workflow efficiency.

The setup process involves installing dependencies, configuring the meta-server with your existing MCP servers, integrating with AI clients like Cline, and verifying the installation. This page covers both inline configuration and file-based configuration approaches, along with detailed explanations of all configuration parameters.

## Prerequisites

Before installing MCP of MCPs, ensure you have the following prerequisites installed on your system:

- **Node.js**: Version 18 or higher
- **npm**: Package manager for Node.js (included with Node.js installation)
- **Existing MCP servers**: One or more MCP servers you wish to aggregate

Sources: [README.md](), [package.json:3-5]()

## Installation

### Local Development Installation

To install MCP of MCPs for local development or testing:

1. Clone the repository:
```bash
git clone <repository-url>
cd mcp-of-mcps
```

2. Install dependencies:
```bash
npm install
```

3. Build the project:
```bash
npm run build
```

The project uses TypeScript and requires compilation before use. The build process is configured through the `tsconfig.json` file with strict type checking enabled.

Sources: [README.md](), [package.json:7-10](), [tsconfig.json]()

### Installation via npm (Production)

For production use or integration with AI clients, you can install MCP of MCPs directly via npm:

```bash
npm install -g mcp-of-mcps
```

Or add it as a dependency to your project:

```bash
npm install mcp-of-mcps
```

Sources: [package.json:2]()

## Configuration Overview

MCP of MCPs supports two primary configuration approaches:

1. **Inline Configuration**: Embedding server configurations directly in the client configuration file
2. **External Configuration File**: Referencing a separate JSON configuration file containing server definitions

Both approaches utilize the same underlying configuration structure defined in the domain types.

```mermaid
graph TD
    A[Client Configuration] --> B{Configuration Method}
    B -->|Inline| C[Direct Server<br/>Definitions in<br/>Client Config]
    B -->|External File| D[Separate<br/>Config File]
    C --> E[ConfigLoader]
    D --> E
    E --> F[Parse & Validate<br/>Configuration]
    F --> G[Initialize<br/>MCP Servers]
    G --> H[Meta-Server<br/>Ready]
```

Sources: [src/config/ConfigLoader.ts](), [src/domain/types.ts]()

## Configuration Structure

### Core Configuration Types

The configuration system is built around several TypeScript interfaces that define the structure of server configurations and environment settings.

```mermaid
classDiagram
    class McpServerConfig {
        +string command
        +string[] args
        +Record~string,string~ env
        +TransportType transport
        +string[] disabled
    }
    
    class EnvironmentConfig {
        +Record~string,string~ variables
    }
    
    class ServerConfiguration {
        +Record~string,McpServerConfig~ mcpServers
        +EnvironmentConfig environment
    }
    
    class TransportType {
        <<enumeration>>
        stdio
        sse
    }
    
    ServerConfiguration --> McpServerConfig
    ServerConfiguration --> EnvironmentConfig
    McpServerConfig --> TransportType
```

Sources: [src/domain/types.ts:1-50]()

### McpServerConfig Interface

Each MCP server is defined using the `McpServerConfig` interface, which specifies how to launch and communicate with the server:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `command` | `string` | Yes | The executable command to launch the server (e.g., `"npx"`, `"python"`, `"node"`) |
| `args` | `string[]` | Yes | Array of command-line arguments passed to the command |
| `env` | `Record<string, string>` | No | Environment variables specific to this server |
| `transport` | `TransportType` | No | Communication protocol: `"stdio"` (default) or `"sse"` |
| `disabled` | `string[]` | No | Array of tool names to disable for this server |

Sources: [src/domain/types.ts:10-25]()

### Environment Configuration

The `EnvironmentConfig` interface allows you to define global environment variables that will be available to all MCP servers:

| Property | Type | Description |
|----------|------|-------------|
| `variables` | `Record<string, string>` | Key-value pairs of environment variable names and values |

Sources: [src/domain/types.ts:30-35]()

## Configuration Methods

### Method 1: Inline Configuration (Cline)

When integrating with Cline or similar AI clients, you can embed the MCP server configurations directly within the client's configuration file.

#### Cline Configuration Example

Add the following to your Cline settings (typically in `.vscode/settings.json` or Cline's configuration UI):

```json
{
  "cline.mcpServers": {
    "mcp-of-mcps": {
      "command": "npx",
      "args": ["-y", "mcp-of-mcps"],
      "env": {
        "MCP_SERVERS": "{\"filesystem\":{\"command\":\"npx\",\"args\":[\"-y\",\"@modelcontextprotocol/server-filesystem\",\"/path/to/allowed/files\"]},\"github\":{\"command\":\"npx\",\"args\":[\"-y\",\"@modelcontextprotocol/server-github\"],\"env\":{\"GITHUB_PERSONAL_ACCESS_TOKEN\":\"your_token_here\"}}}"
      }
    }
  }
}
```

In this approach, the `MCP_SERVERS` environment variable contains a JSON-encoded string of all server configurations. The meta-server will parse this string at runtime to discover and initialize the configured MCP servers.

Sources: [README.md](), [src/config/ConfigLoader.ts:15-40]()

#### Configuration Flow for Inline Method

```mermaid
sequenceDiagram
    participant Client as Cline/AI Client
    participant Meta as MCP of MCPs
    participant CL as ConfigLoader
    participant Env as Environment
    participant MCP as MCP Servers

    Client->>+Meta: Launch with env vars
    Meta->>+CL: loadConfig()
    CL->>+Env: Read MCP_SERVERS
    Env-->>-CL: JSON string
    CL->>CL: Parse JSON
    CL->>CL: Validate schema
    CL-->>-Meta: ServerConfiguration
    Meta->>+MCP: Initialize servers
    MCP-->>-Meta: Servers ready
    Meta-->>-Client: Meta-server ready
```

Sources: [src/config/ConfigLoader.ts:45-80](), [src/index.ts:1-30]()

### Method 2: External Configuration File

For more maintainable configurations, especially when managing multiple MCP servers, you can use an external JSON configuration file.

#### Creating a Configuration File

Create a file named `mcp-config.json` in your project root:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/files"],
      "transport": "stdio"
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
      }
    },
    "database": {
      "command": "python",
      "args": ["-m", "mcp_server_database"],
      "env": {
        "DB_CONNECTION_STRING": "postgresql://localhost/mydb"
      },
      "disabled": ["drop_table", "truncate_table"]
    }
  },
  "environment": {
    "variables": {
      "LOG_LEVEL": "info",
      "MCP_TIMEOUT": "30000"
    }
  }
}
```

Sources: [src/domain/types.ts:40-60](), [README.md]()

#### Referencing the Configuration File

To use the external configuration file, reference it via the `MCP_CONFIG_FILE` environment variable:

```json
{
  "cline.mcpServers": {
    "mcp-of-mcps": {
      "command": "npx",
      "args": ["-y", "mcp-of-mcps"],
      "env": {
        "MCP_CONFIG_FILE": "/absolute/path/to/mcp-config.json"
      }
    }
  }
}
```

Sources: [src/config/ConfigLoader.ts:85-110](), [README.md]()

#### Configuration Loading Priority

The ConfigLoader implements the following priority order when loading configurations:

```mermaid
graph TD
    A[ConfigLoader.loadConfig] --> B{MCP_CONFIG_FILE<br/>exists?}
    B -->|Yes| C[Read file]
    B -->|No| D{MCP_SERVERS<br/>exists?}
    C --> E[Parse JSON file]
    D -->|Yes| F[Parse JSON string]
    D -->|No| G[Return empty<br/>configuration]
    E --> H[Validate schema]
    F --> H
    H --> I{Valid?}
    I -->|Yes| J[Return<br/>ServerConfiguration]
    I -->|No| K[Throw error]
```

Sources: [src/config/ConfigLoader.ts:25-75]()

## Configuration Parameters Reference

### Server-Level Parameters

#### Command Configuration

The `command` and `args` parameters define how to launch each MCP server:

```typescript
{
  "my-server": {
    "command": "npx",  // or "node", "python", "python3", absolute path to binary
    "args": ["-y", "@my-org/my-mcp-server", "--port", "3000"]
  }
}
```

**Common Command Patterns:**

| Runtime | Command | Example Args |
|---------|---------|--------------|
| Node.js (npx) | `"npx"` | `["-y", "package-name"]` |
| Node.js (direct) | `"node"` | `["path/to/server.js"]` |
| Python | `"python"` or `"python3"` | `["-m", "module_name"]` |
| Binary | `"/usr/local/bin/server"` | `["--config", "path"]` |

Sources: [src/domain/types.ts:10-15](), [README.md]()

#### Transport Types

MCP of MCPs supports two transport mechanisms for server communication:

| Transport | Value | Description | Use Case |
|-----------|-------|-------------|----------|
| Standard I/O | `"stdio"` | Communication via stdin/stdout (default) | Most MCP servers, local processes |
| Server-Sent Events | `"sse"` | HTTP-based streaming communication | Remote servers, web-based MCPs |

```json
{
  "local-server": {
    "command": "node",
    "args": ["server.js"],
    "transport": "stdio"
  },
  "remote-server": {
    "command": "node",
    "args": ["sse-server.js"],
    "transport": "sse"
  }
}
```

Sources: [src/domain/types.ts:20-25]()

#### Environment Variables

Server-specific environment variables are defined in the `env` object:

```json
{
  "github-server": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": {
      "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxxx",
      "GITHUB_API_URL": "https://api.github.com"
    }
  }
}
```

Environment variables defined at the server level override global environment variables with the same name.

Sources: [src/domain/types.ts:15-20](), [src/config/ConfigLoader.ts:40-55]()

#### Disabled Tools

The `disabled` array allows you to selectively disable specific tools from an MCP server:

```json
{
  "database-server": {
    "command": "python",
    "args": ["-m", "mcp_server_database"],
    "disabled": ["drop_database", "drop_table", "truncate_table"]
  }
}
```

This is useful for:
- Security: Preventing access to dangerous operations
- Optimization: Reducing the tool set to only what's needed
- Testing: Temporarily disabling problematic tools

Sources: [src/domain/types.ts:22-25]()

### Global Environment Configuration

Global environment variables are defined in the top-level `environment` section:

```json
{
  "mcpServers": { /* ... */ },
  "environment": {
    "variables": {
      "LOG_LEVEL": "debug",
      "MCP_TIMEOUT": "60000",
      "NODE_ENV": "production"
    }
  }
}
```

These variables are available to all MCP servers unless overridden at the server level.

Sources: [src/domain/types.ts:30-40]()

## Complete Configuration Examples

### Example 1: Multi-Server Development Setup

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${HOME}/projects"],
      "transport": "stdio"
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "my-mcp-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      },
      "disabled": ["drop_database"]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "${BRAVE_API_KEY}"
      }
    }
  },
  "environment": {
    "variables": {
      "LOG_LEVEL": "info",
      "MCP_TIMEOUT": "30000"
    }
  }
}
```

Sources: [README.md](), [src/domain/types.ts:1-60]()

### Example 2: Minimal Production Setup

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/var/app/data"]
    },
    "api-tools": {
      "command": "node",
      "args": ["/opt/mcp-servers/api-tools/index.js"]
    }
  }
}
```

Sources: [src/domain/types.ts:40-60]()

## Testing the Setup

### Verifying Installation

After configuration, verify that MCP of MCPs is properly installed and can be launched:

```bash
# For global installation
npx mcp-of-mcps --version

# For local development
npm run dev
```

Sources: [package.json:7-10]()

### Testing Configuration Validity

You can test your configuration file for syntax and schema validity:

```bash
# Test external config file
MCP_CONFIG_FILE=/path/to/mcp-config.json npx mcp-of-mcps --validate

# Test inline config
MCP_SERVERS='{"test":{"command":"node","args":["test.js"]}}' npx mcp-of-mcps --validate
```

Sources: [src/config/ConfigLoader.ts:1-50]()

### Testing with Cline

To test the integration with Cline:

1. **Open Cline Settings**: Access VS Code settings or Cline's configuration panel
2. **Add MCP of MCPs Configuration**: Use one of the configuration methods described above
3. **Restart Cline**: Reload the Cline extension or restart VS Code
4. **Verify Tool Discovery**: Check that tools from your configured MCP servers appear in Cline's tool list
5. **Test Tool Execution**: Try executing a tool to verify end-to-end functionality

```mermaid
sequenceDiagram
    participant User
    participant Cline
    participant Meta as MCP of MCPs
    participant FS as Filesystem Server
    participant GH as GitHub Server

    User->>+Cline: Start Cline
    Cline->>+Meta: Initialize
    Meta->>Meta: Load config
    Meta->>+FS: Connect
    FS-->>-Meta: Tools list
    Meta->>+GH: Connect
    GH-->>-Meta: Tools list
    Meta->>Meta: Merge & index tools
    Meta-->>-Cline: Combined tool list
    Cline-->>-User: Ready (tools available)
    
    User->>+Cline: Request: "Read config file"
    Cline->>Cline: Semantic search
    Cline->>+Meta: Call filesystem.read_file
    Meta->>+FS: Execute read_file
    FS-->>-Meta: File contents
    Meta-->>-Cline: Result
    Cline-->>-User: Display file contents
```

Sources: [src/index.ts:1-50](), [README.md]()

### Troubleshooting Common Issues

#### Issue: Configuration Not Loading

**Symptoms**: Meta-server starts but no tools are available

**Solutions**:
1. Verify environment variable names are correct (`MCP_SERVERS` or `MCP_CONFIG_FILE`)
2. Check JSON syntax in configuration file or inline string
3. Ensure file path is absolute when using `MCP_CONFIG_FILE`
4. Review ConfigLoader error messages in logs

Sources: [src/config/ConfigLoader.ts:55-80]()

#### Issue: MCP Server Fails to Start

**Symptoms**: Specific server not responding or timing out

**Solutions**:
1. Test the server command independently in terminal
2. Verify all required environment variables are set
3. Check that the command path is correct and executable exists
4. Review server-specific logs for initialization errors
5. Ensure transport type matches the server's implementation

Sources: [src/domain/types.ts:10-30]()

#### Issue: Tools Not Appearing

**Symptoms**: Server connects but tools are missing

**Solutions**:
1. Check the `disabled` array isn't excluding needed tools
2. Verify the server properly implements the MCP protocol
3. Review tool discovery logs in debug mode
4. Ensure semantic indexing has completed

Sources: [src/domain/types.ts:22-25]()

## Advanced Configuration

### Using Environment Variable Substitution

MCP of MCPs supports environment variable substitution in configuration values using the `${VAR_NAME}` syntax:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${PROJECT_DIR}/src"]
    }
  }
}
```

This allows you to:
- Keep secrets out of configuration files
- Share configurations across different environments
- Use system-level environment variables

Sources: [src/config/ConfigLoader.ts:90-120]()

### Dynamic Configuration Loading

For advanced use cases, you can programmatically load and modify configurations at runtime:

```typescript
import { ConfigLoader } from 'mcp-of-mcps';

const loader = new ConfigLoader();
const config = await loader.loadConfig();

// Modify configuration
config.mcpServers['new-server'] = {
  command: 'node',
  args: ['server.js']
};

// Reinitialize with modified config
await loader.applyConfig(config);
```

Sources: [src/config/ConfigLoader.ts:1-30]()

## Summary

Setting up MCP of MCPs involves:

1. **Installation**: Installing via npm globally or as a project dependency
2. **Configuration**: Choosing between inline or file-based configuration methods
3. **Server Definition**: Defining each MCP server with command, args, environment variables, and optional parameters
4. **Integration**: Connecting to AI clients like Cline through their configuration systems
5. **Testing**: Verifying the setup through validation commands and tool execution

The configuration system provides flexibility through multiple configuration methods, environment variable support, selective tool disabling, and both stdio and SSE transport options. The ConfigLoader handles parsing, validation, and initialization of all configured MCP servers, presenting them as a unified meta-server to AI clients.

By following this guide, you can successfully configure MCP of MCPs to aggregate multiple MCP servers, enabling efficient tool discovery and execution with reduced token usage for AI agent workflows.

Sources: [README.md](), [src/config/ConfigLoader.ts](), [src/domain/types.ts](), [src/index.ts](), [package.json]()