# AG-UI Protocol (Agent-User Interface)

## Purpose
The AG-UI protocol provides real-time event streaming for building interactive user interfaces that visualize agent behavior, thoughts, and progress.

## Classification
- **Domain:** Protocol Specification
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

AG-UI (Agent-User Interface) is a real-time event streaming protocol designed for building responsive UIs. It provides:

- **Event Streaming**: Real-time updates via Server-Sent Events (SSE)
- **WebSocket Fallback**: Alternative transport for incompatible environments
- **UI State Management**: Track and synchronize UI state with agent state
- **User Interactions**: Bidirectional communication for user input
- **Progress Tracking**: Real-time progress updates for long-running tasks

## Key Concepts

### Event Types

AG-UI defines several standard event types:

| Event Type | Description | Direction |
|------------|-------------|-----------|
| `agent.thinking` | Agent is processing | Agent → UI |
| `agent.response` | Agent completed a response | Agent → UI |
| `state.update` | UI state changed | Agent → UI |
| `progress.update` | Task progress changed | Agent → UI |
| `user.input.request` | Agent needs user input | Agent → UI |
| `user.input.response` | User provided input | UI → Agent |
| `error` | An error occurred | Agent → UI |

### Event Format

All AG-UI events follow this structure:

```json
{
  "type": "agent.thinking",
  "timestamp": 1697280000000,
  "agent_id": "frontend-agent",
  "payload": {
    "message": "Analyzing component structure...",
    "progress": 0.3,
    "metadata": {
      "file": "src/App.tsx"
    }
  },
  "event_id": "evt-12345"
}
```

### UI State

UI state represents the current visual state of the interface:

```json
{
  "state_id": "state-abc123",
  "agent_id": "frontend-agent",
  "components": {
    "sidebar": {
      "visible": true,
      "active_tab": "files"
    },
    "editor": {
      "current_file": "src/App.tsx",
      "cursor_position": { "line": 45, "column": 12 }
    },
    "terminal": {
      "visible": true,
      "output_lines": 150
    }
  },
  "theme": "dark",
  "updated_at": "2025-10-14T10:30:15Z"
}
```

### User Interaction

User interactions capture user input requests and responses:

```json
{
  "interaction_type": "confirmation",
  "prompt": "Delete 3 files. Proceed?",
  "options": ["yes", "no", "cancel"],
  "default": "cancel",
  "timeout_seconds": 30
}
```

## Endpoints

### Event Streaming

#### `GET /ag-ui/events`
Establish a Server-Sent Events stream.

**Query Parameters:**
- `agent_id`: Filter events from specific agent (optional)
- `event_types`: Comma-separated list of event types to receive (optional)

**Response:** SSE stream

**Example SSE Stream:**
```
event: agent.thinking
data: {"type":"agent.thinking","timestamp":1697280000000,...}

event: progress.update
data: {"type":"progress.update","timestamp":1697280001500,...}

event: agent.response
data: {"type":"agent.response","timestamp":1697280005000,...}
```

#### `WS /ag-ui/websocket`
Establish a WebSocket connection (alternative to SSE).

**Connection Protocol:**
```javascript
const ws = new WebSocket('ws://gateway:8080/ag-ui/websocket');

ws.onmessage = (event) => {
  const agentEvent = JSON.parse(event.data);
  console.log('Received:', agentEvent.type);
};
```

### State Management

#### `POST /ag-ui/state`
Update or create UI state.

**Request Body:** UIState

**Response:**
```json
{
  "state_id": "state-abc123",
  "updated_at": "2025-10-14T10:30:15Z"
}
```

#### `GET /ag-ui/state`
Get current UI state.

**Query Parameters:**
- `agent_id`: Agent whose state to retrieve (required)

**Response:** UIState

#### `PATCH /ag-ui/state`
Partially update UI state (merge changes).

**Request Body:** Partial UIState

### User Interaction

#### `POST /ag-ui/interaction`
Agent requests user input or confirmation.

**Request Body:** UserInteraction

**Response:** AgentResponse (once user responds)

**Example:**
```json
{
  "interaction_id": "int-789",
  "status": "responded",
  "user_response": {
    "selection": "yes",
    "responded_at": "2025-10-14T10:31:00Z"
  }
}
```

## Protocol Flow

### Real-time Updates Flow

```mermaid
sequenceDiagram
    participant UI as Web UI
    participant Gateway
    participant EventBus
    participant Agent

    UI->>Gateway: GET /ag-ui/events (SSE)
    Gateway->>EventBus: Subscribe client
    Note over UI,Gateway: Connection established

    Agent->>Gateway: POST /ag-ui/state (thinking)
    Gateway->>EventBus: Publish event
    EventBus->>Gateway: Broadcast to subscribers
    Gateway->>UI: SSE: agent.thinking

    Agent->>Gateway: POST /ag-ui/state (progress: 0.5)
    Gateway->>EventBus: Publish event
    EventBus->>UI: SSE: progress.update

    Agent->>Gateway: POST /ag-ui/state (response complete)
    Gateway->>EventBus: Publish event
    EventBus->>UI: SSE: agent.response
```

### User Interaction Flow

```mermaid
sequenceDiagram
    participant Agent
    participant Gateway
    participant EventBus
    participant UI
    participant User

    Agent->>Gateway: POST /ag-ui/interaction (request input)
    Gateway->>EventBus: Publish interaction request
    EventBus->>UI: SSE: user.input.request
    UI->>User: Display prompt
    User->>UI: Provide input
    UI->>Gateway: POST /ag-ui/interaction/:id/response
    Gateway->>Agent: Forward response
    Agent-->>Gateway: Continue processing
```

## Event Delivery Guarantees

- **At-least-once delivery**: Events may be delivered multiple times
- **Order preservation**: Events from same agent are delivered in order
- **Best-effort timing**: Real-time delivery, but no strict latency guarantee
- **Connection resilience**: Automatic reconnection on disconnect

## Connection Management

### Heartbeat

Gateway sends periodic heartbeat events to keep connections alive:

```
event: heartbeat
data: {"timestamp":1697280000000}
```

**Default interval**: 30 seconds

### Reconnection

Clients should implement exponential backoff for reconnection:

```javascript
let reconnectDelay = 1000; // Start at 1 second

function connect() {
  const es = new EventSource('/ag-ui/events');

  es.onerror = () => {
    es.close();
    setTimeout(connect, reconnectDelay);
    reconnectDelay = Math.min(reconnectDelay * 2, 30000); // Max 30s
  };

  es.onopen = () => {
    reconnectDelay = 1000; // Reset on successful connection
  };
}
```

### Event ID Tracking

Clients can track the last received event ID for replay after reconnection:

```
GET /ag-ui/events?last_event_id=evt-12345
```

The gateway will replay missed events if available (limited buffer).

## Error Handling

Errors are delivered as events:

```json
{
  "type": "error",
  "timestamp": 1697280000000,
  "agent_id": "frontend-agent",
  "payload": {
    "error_code": "EXECUTION_FAILED",
    "message": "Failed to execute command",
    "details": {
      "command": "npm install",
      "exit_code": 1
    }
  }
}
```

### HTTP Error Codes

| Code | Description |
|------|-------------|
| 400 | Invalid event format or state |
| 401 | Authentication required |
| 403 | Not authorized for this agent |
| 429 | Rate limit exceeded |
| 503 | Event bus unavailable |

## Performance Considerations

### Connection Limits

- **Max connections per IP**: 10 (configurable)
- **Max connections total**: 1000 (configurable)
- **Connection timeout**: 5 minutes of inactivity

### Event Rate Limiting

- **Max events per agent**: 100/second
- **Max event size**: 64KB
- **Event buffer size**: 1000 events per agent

### Scalability

For multi-instance deployments, AG-UI uses Redis pub/sub to broadcast events across gateway instances:

```
Gateway Instance 1 → Redis Pub/Sub → Gateway Instance 2 → Connected Clients
```

## Authentication

AG-UI connections require authentication:

**Option 1: Query Parameter (SSE)**
```
GET /ag-ui/events?token=<jwt-token>
```

**Option 2: Cookie (Web)**
```
Cookie: auth_token=<jwt-token>
```

**Option 3: WebSocket Protocol**
```javascript
const ws = new WebSocket('ws://gateway/ag-ui/websocket', ['bearer', token]);
```

## Implementation Notes

- SSE is preferred for browser clients (simpler, HTTP/2 friendly)
- WebSocket is better for bidirectional, low-latency scenarios
- Events are **fire-and-forget**; no ACKs required from clients
- State updates are **eventual consistent** across clients
- Long polling fallback is not implemented (use WebSocket if SSE unavailable)

## Browser Compatibility

**SSE Support:**
- Chrome/Edge: ✓
- Firefox: ✓
- Safari: ✓
- IE11: ✗ (use WebSocket)

**WebSocket Support:**
- All modern browsers: ✓

## Related Documentation

- [AG-UI Event Catalog](events.md)
- [AG-UI State Management](state.md)
- [AG-UI Client Libraries](clients.md)
- [Event Bus Architecture](../../core-services/event-bus/overview.md)

## Relationships
- **Parent Nodes:** [protocols/index.md](../index.md)
- **Child Nodes:**
  - events.md (event type catalog)
  - state.md (state management patterns)
  - clients.md (client library guides)
- **Related Nodes:**
  - [core-services/event-bus/](../../core-services/event-bus/) - implements event distribution
  - [infrastructure/redis/](../../infrastructure/redis/) - provides pub/sub for events

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created AG-UI protocol overview from design document
