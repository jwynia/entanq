# MCP Protocol (Model Context Protocol)

## Purpose
The Model Context Protocol (MCP) enables agents to register tools, invoke functions, and manage execution context in a standardized way.

## Classification
- **Domain:** Protocol Specification
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

MCP (Model Context Protocol) is a RESTful protocol designed for tool registration and invocation. It provides:

- **Tool Registration**: Agents can register callable tools/functions
- **Tool Discovery**: Find available tools by capability or provider
- **Tool Invocation**: Execute registered tools with parameters
- **Context Management**: Maintain execution context across tool calls
- **Schema Validation**: JSON Schema for tool inputs and outputs

## Key Concepts

### Tool Definition

A tool is a callable function with defined inputs and outputs:

```json
{
  "name": "file_reader",
  "description": "Read contents of a file from the filesystem",
  "input_schema": {
    "type": "object",
    "properties": {
      "path": {
        "type": "string",
        "description": "Absolute file path"
      },
      "encoding": {
        "type": "string",
        "enum": ["utf-8", "ascii", "base64"],
        "default": "utf-8"
      }
    },
    "required": ["path"]
  },
  "output_schema": {
    "type": "object",
    "properties": {
      "content": { "type": "string" },
      "size": { "type": "number" }
    }
  },
  "provider_id": "filesystem-agent"
}
```

### Tool Invocation

```json
{
  "tool": "file_reader",
  "parameters": {
    "path": "/workspace/project/src/app.ts",
    "encoding": "utf-8"
  },
  "context_id": "ctx-abc123"
}
```

### Tool Result

```json
{
  "tool": "file_reader",
  "result": {
    "content": "import { Hono } from 'hono';\n...",
    "size": 1543
  },
  "execution_time_ms": 45,
  "context_id": "ctx-abc123"
}
```

### Context

Context maintains state across multiple tool invocations:

```json
{
  "context_id": "ctx-abc123",
  "data": {
    "workspace_path": "/workspace/project",
    "current_file": "/workspace/project/src/app.ts",
    "variables": {
      "user_preference": "verbose"
    }
  },
  "created_at": "2025-10-14T10:00:00Z",
  "expires_at": "2025-10-14T11:00:00Z"
}
```

## Endpoints

### Tool Registration

#### `POST /mcp/tools/register`
Register a new tool with the gateway.

**Request Body:** ToolDefinition

**Response:**
```json
{
  "tool_id": "tool-uuid-123",
  "name": "file_reader",
  "registered_at": "2025-10-14T10:00:00Z"
}
```

#### `GET /mcp/tools`
List all registered tools.

**Query Parameters:**
- `provider_id`: Filter by provider (optional)
- `capability`: Filter by capability tag (optional)

**Response:**
```json
{
  "tools": [
    {
      "tool_id": "...",
      "name": "file_reader",
      "description": "...",
      "provider_id": "filesystem-agent"
    }
  ],
  "total": 25,
  "page": 1
}
```

#### `GET /mcp/tools/:toolId`
Get details of a specific tool.

**Response:** Full ToolDefinition

### Tool Invocation

#### `POST /mcp/tools/:toolId/invoke`
Invoke a tool with parameters.

**Request Body:** ToolInvocation

**Response:** ToolResult

### Context Management

#### `POST /mcp/context`
Create a new execution context.

**Request Body:**
```json
{
  "data": {
    "workspace_path": "/workspace/project"
  },
  "ttl_seconds": 3600
}
```

**Response:**
```json
{
  "context_id": "ctx-abc123",
  "expires_at": "2025-10-14T11:00:00Z"
}
```

#### `GET /mcp/context/:contextId`
Retrieve a context.

**Response:** ContextData

#### `PUT /mcp/context/:contextId`
Update context data.

#### `DELETE /mcp/context/:contextId`
Delete a context (cleanup).

## Protocol Flow

### Tool Registration and Invocation

```mermaid
sequenceDiagram
    participant Agent as Tool Provider Agent
    participant Gateway
    participant Registry
    participant Client

    Agent->>Gateway: POST /mcp/tools/register
    Gateway->>Registry: Store tool definition
    Registry-->>Gateway: tool_id
    Gateway-->>Agent: Registration confirmed

    Note over Client,Registry: Later...

    Client->>Gateway: GET /mcp/tools?capability=filesystem
    Gateway->>Registry: Query tools
    Registry-->>Gateway: Matching tools
    Gateway-->>Client: Tool list

    Client->>Gateway: POST /mcp/tools/:toolId/invoke
    Gateway->>Agent: Route to provider
    Agent->>Agent: Execute tool logic
    Agent-->>Gateway: Tool result
    Gateway-->>Client: Result with context
```

### Context Management Flow

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Cache

    Client->>Gateway: POST /mcp/context
    Gateway->>Cache: Store context (Redis)
    Cache-->>Gateway: context_id
    Gateway-->>Client: context_id

    Client->>Gateway: POST /mcp/tools/tool1/invoke (with context_id)
    Gateway->>Cache: Retrieve context
    Gateway->>Gateway: Execute tool with context
    Gateway->>Cache: Update context
    Gateway-->>Client: Result

    Client->>Gateway: POST /mcp/tools/tool2/invoke (same context_id)
    Gateway->>Cache: Retrieve updated context
    Gateway->>Gateway: Execute tool with context
    Gateway-->>Client: Result (context preserved)
```

## Error Handling

MCP uses standard HTTP status codes plus custom error details:

```json
{
  "error": {
    "code": "TOOL_EXECUTION_FAILED",
    "message": "Tool execution failed due to invalid parameters",
    "details": {
      "tool": "file_reader",
      "parameter_errors": [
        {
          "field": "path",
          "message": "Path does not exist"
        }
      ]
    }
  }
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| TOOL_NOT_FOUND | 404 | Tool ID does not exist |
| INVALID_PARAMETERS | 400 | Parameters don't match input schema |
| TOOL_EXECUTION_FAILED | 500 | Tool executed but failed |
| CONTEXT_EXPIRED | 410 | Context has expired |
| CONTEXT_NOT_FOUND | 404 | Context ID does not exist |
| PROVIDER_UNAVAILABLE | 503 | Tool provider is offline |

## Tool Categories

MCP tools are categorized by capability:

- **Filesystem**: `file_reader`, `file_writer`, `directory_list`
- **Network**: `http_fetch`, `api_call`
- **Data Processing**: `json_transform`, `csv_parse`
- **Code Execution**: `javascript_eval`, `python_exec`
- **Search**: `text_search`, `semantic_search`
- **System**: `env_var_get`, `command_exec`

## Context Scope

Contexts can have different scopes:

1. **Session Context**: Tied to a user session, expires with session
2. **Workflow Context**: Shared across a multi-step workflow
3. **Global Context**: Persistent configuration/preferences
4. **Tool-Specific Context**: Private to a specific tool provider

## Authentication

MCP endpoints require authentication via:
- JWT token in `Authorization: Bearer <token>` header, or
- API key in `X-API-Key` header

Tool providers authenticate using provider-specific credentials in the ToolDefinition.

## Versioning

Current version: **1.0**

Tool definitions include a `version` field for API versioning:

```json
{
  "name": "file_reader",
  "version": "1.2.0",
  ...
}
```

## Implementation Notes

- Tool invocation is **synchronous** with configurable timeouts
- Context is stored in Redis with TTL (default 1 hour)
- Input/output validation uses JSON Schema Draft 7
- Large tool results (>1MB) should use streaming or chunking
- Tool providers are responsible for idempotency
- Context updates are atomic (no partial updates)

## Transport Options

MCP supports multiple transports:

1. **HTTP/REST**: Standard RESTful endpoints (primary)
2. **stdio**: For local/containerized tools (planned)
3. **SSE**: For streaming tool outputs (planned)

## Related Documentation

- [MCP Endpoints Specification](endpoints.md)
- [MCP Tool Examples](examples.md)
- [Tool Schema Guidelines](schemas.md)
- [Translation: OpenAI ↔ MCP](../../integrations/openai/translation.md)

## Relationships
- **Parent Nodes:** [protocols/index.md](../index.md)
- **Child Nodes:**
  - endpoints.md (detailed endpoint specs)
  - examples.md (tool examples)
  - schemas.md (JSON schema patterns)
- **Related Nodes:**
  - [core-services/registry/](../../core-services/registry/) - stores tool definitions
  - [infrastructure/redis/](../../infrastructure/redis/) - manages context storage

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created MCP protocol overview from design document
