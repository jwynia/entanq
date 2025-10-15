# A2A Protocol (Agent-to-Agent)

## Purpose
The A2A protocol enables agents to delegate tasks to each other, discover capabilities, and coordinate multi-agent workflows using a standardized JSON-RPC 2.0 interface.

## Classification
- **Domain:** Protocol Specification
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

A2A (Agent-to-Agent) is a JSON-RPC 2.0-based protocol designed for agent-to-agent communication. It provides:

- **Task Delegation**: Agents can request other agents to perform tasks
- **Capability Discovery**: Find agents by their advertised capabilities
- **Agent Registration**: Agents can register themselves with the gateway
- **Task Management**: Track task status and cancel running tasks
- **Message Passing**: Simple message exchange between agents

## Key Concepts

### Agent Card

An Agent Card is the self-description document that agents publish to advertise their capabilities:

```json
{
  "agent_id": "frontend-agent",
  "name": "Frontend Development Agent",
  "description": "Specializes in React, TypeScript, and UI development",
  "capabilities": ["typescript", "react", "ui-development", "testing"],
  "protocols": ["opencode", "a2a"],
  "endpoint": "http://frontend-container:4096",
  "authentication": {
    "type": "api_key",
    "key": "agent-specific-key"
  },
  "metadata": {
    "version": "1.0.0",
    "author": "DevTeam"
  }
}
```

### Task Request

Tasks are units of work that agents delegate to each other:

```json
{
  "jsonrpc": "2.0",
  "method": "task.execute",
  "params": {
    "task_type": "code_review",
    "content": "Review this TypeScript code for best practices",
    "required_capabilities": ["typescript", "code_review"],
    "context": {
      "file_path": "/src/app.ts",
      "priority": "high"
    },
    "timeout_ms": 30000
  },
  "id": "task-12345"
}
```

### Task Response

```json
{
  "jsonrpc": "2.0",
  "result": {
    "task_id": "task-12345",
    "status": "completed",
    "output": {
      "review": "Code looks good with minor suggestions...",
      "suggestions": [...]
    },
    "agent_id": "review-agent"
  },
  "id": "task-12345"
}
```

## Endpoints

### Agent Registration and Discovery

#### `POST /a2a/register`
Register an agent with the gateway.

**Request Body:** AgentCard

**Response:**
```json
{
  "agent_id": "generated-or-provided-id"
}
```

#### `GET /a2a/discover?capabilities=typescript,react`
Discover agents by capabilities.

**Query Parameters:**
- `capabilities`: Comma-separated list of required capabilities (optional)

**Response:**
```json
{
  "agents": [
    { "agent_id": "...", "name": "...", ... }
  ]
}
```

#### `GET /.well-known/agent.json`
Retrieve the gateway's own agent card.

### Task Execution

#### `POST /a2a/task`
Execute a task via an appropriate agent.

**Request Body:** A2ATaskRequest (JSON-RPC format)

**Response:** A2ATaskResponse

#### `GET /a2a/task/:taskId`
Get the current status of a task.

**Response:**
```json
{
  "task_id": "task-12345",
  "status": "running|completed|failed|pending",
  "created_at": "2025-10-14T10:00:00Z",
  "completed_at": "2025-10-14T10:01:30Z",
  "output": {...}
}
```

#### `POST /a2a/task/:taskId/cancel`
Cancel a running task.

### Message Passing

#### `POST /a2a/message`
Send a direct message to another agent.

**Request Body:**
```json
{
  "jsonrpc": "2.0",
  "method": "message.send",
  "params": {
    "to_agent_id": "target-agent",
    "content": "Hello from agent A",
    "message_type": "notification"
  },
  "id": "msg-001"
}
```

## Protocol Flow

### Task Delegation Flow

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Registry
    participant TargetAgent

    Client->>Gateway: POST /a2a/task (with capabilities)
    Gateway->>Registry: Discover agents with capabilities
    Registry-->>Gateway: Matching agents list
    Gateway->>Gateway: Select best agent
    Gateway->>TargetAgent: Translate & send task
    TargetAgent-->>Gateway: Task result
    Gateway-->>Client: A2A formatted response
```

### Agent Registration Flow

```mermaid
sequenceDiagram
    participant Agent
    participant Gateway
    participant Registry
    participant Database

    Agent->>Gateway: POST /a2a/register (AgentCard)
    Gateway->>Gateway: Validate AgentCard
    Gateway->>Registry: Register agent
    Registry->>Database: Store agent metadata
    Registry->>Registry: Index capabilities
    Registry-->>Gateway: agent_id
    Gateway-->>Agent: Registration confirmation
```

## Error Handling

A2A uses JSON-RPC 2.0 error format:

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": 2001,
    "message": "Agent not found",
    "data": {
      "agent_id": "unknown-agent",
      "available_agents": 5
    }
  },
  "id": "task-12345"
}
```

### Common Error Codes

| Code | Name | Description |
|------|------|-------------|
| 2001 | AGENT_NOT_FOUND | No agent with requested ID |
| 2002 | AGENT_UNAVAILABLE | Agent exists but is offline |
| 2003 | CAPABILITY_MISMATCH | No agent has required capabilities |
| 3001 | TASK_TIMEOUT | Task exceeded timeout limit |
| 3002 | TASK_FAILED | Task execution failed |
| 3003 | INVALID_TASK_TYPE | Unsupported task type |

## Authentication

A2A endpoints require authentication via:
- JWT token in `Authorization: Bearer <token>` header, or
- API key in `X-API-Key` header

Agent-to-agent communication may use additional agent-specific authentication as specified in the AgentCard.

## Versioning

Current version: **1.0**

Version is specified in the JSON-RPC request if needed for future compatibility:

```json
{
  "jsonrpc": "2.0",
  "method": "task.execute",
  "params": {
    "protocol_version": "1.0",
    ...
  }
}
```

## Implementation Notes

- Task delegation is **synchronous** by default (blocks until completion)
- Long-running tasks should use the task status endpoint for polling
- The gateway selects agents using capability matching and load balancing
- All task context is preserved and can be accessed by the executing agent
- Agents can reject tasks they cannot handle

## Related Documentation

- [A2A Endpoints Specification](endpoints.md)
- [A2A Message Examples](examples.md)
- [Translation: OpenCode ↔ A2A](../../integrations/opencode/translation.md)
- [Orchestration Service](../../core-services/orchestration/overview.md)

## Relationships
- **Parent Nodes:** [protocols/index.md](../index.md)
- **Child Nodes:**
  - endpoints.md (detailed endpoint specs)
  - examples.md (message examples)
- **Related Nodes:**
  - [core-services/registry/](../../core-services/registry/) - manages agent registration
  - [core-services/orchestration/](../../core-services/orchestration/) - executes A2A tasks

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created A2A protocol overview from design document
