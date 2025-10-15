# Event Bus

## Purpose
Distributes real-time events to connected AG-UI clients via SSE or WebSocket, with multi-instance coordination via Redis pub/sub.

## Classification
- **Domain:** Core Service
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

The Event Bus handles real-time event streaming for AG-UI protocol. It provides:

- SSE (Server-Sent Events) connection management
- WebSocket fallback support
- Event broadcasting to subscribers
- Multi-instance coordination via Redis pub/sub
- Connection lifecycle management
- Event buffering for reliability

## Key Responsibilities

1. **Connection Management**: Track SSE/WebSocket connections per client
2. **Event Distribution**: Broadcast events to relevant subscribers
3. **Filtering**: Filter events by agent_id or event type
4. **Multi-Instance Coordination**: Use Redis pub/sub to broadcast across gateway instances
5. **Buffering**: Buffer recent events for reconnection replay

## Core Architecture

```typescript
class EventBusService {
  private connections = new Map<string, Connection>();
  private redisSubscriber: Redis;
  private redisPublisher: Redis;

  constructor(redis: RedisClient) {
    this.redisSubscriber = redis.duplicate();
    this.redisPublisher = redis.duplicate();
    this.setupRedisSubscription();
  }

  // Connection management
  async addConnection(clientId: string, connection: Connection): Promise<void>;
  async removeConnection(clientId: string): Promise<void>;

  // Event publishing
  async publishEvent(event: AGUIEvent): Promise<void>;
  private async broadcastToConnections(event: AGUIEvent): Promise<void>;

  // Multi-instance coordination
  private async setupRedisSubscription(): Promise<void>;
  private async handleRedisEvent(channel: string, message: string): Promise<void>;
}
```

## Event Flow

### Single Instance

```mermaid
sequenceDiagram
    participant Agent
    participant EventBus
    participant ClientA
    participant ClientB

    ClientA->>EventBus: Connect (SSE)
    ClientB->>EventBus: Connect (SSE)

    Agent->>EventBus: publishEvent(event)
    EventBus->>EventBus: Filter subscribers
    EventBus->>ClientA: SSE: event
    EventBus->>ClientB: SSE: event
```

### Multi-Instance

```mermaid
sequenceDiagram
    participant Agent
    participant GatewayA
    participant Redis
    participant GatewayB
    participant Client

    Client->>GatewayB: Connect (SSE)

    Agent->>GatewayA: publishEvent(event)
    GatewayA->>Redis: PUBLISH events:channel event
    Redis->>GatewayA: (local broadcast)
    Redis->>GatewayB: (remote broadcast)
    GatewayB->>Client: SSE: event
```

## Connection Types

### Server-Sent Events (SSE)

```typescript
// Hono SSE endpoint
app.get('/ag-ui/events', async (c) => {
  const clientId = generateClientId();
  const agentFilter = c.req.query('agent_id');

  return streamSSE(c, async (stream) => {
    const connection: SSEConnection = {
      clientId,
      type: 'sse',
      stream,
      filters: { agent_id: agentFilter },
      created_at: new Date()
    };

    await eventBus.addConnection(clientId, connection);

    // Heartbeat
    const heartbeatInterval = setInterval(() => {
      stream.writeSSE({
        event: 'heartbeat',
        data: JSON.stringify({ timestamp: Date.now() })
      });
    }, 30000);

    // Cleanup on disconnect
    stream.onAbort(() => {
      clearInterval(heartbeatInterval);
      eventBus.removeConnection(clientId);
    });
  });
});
```

### WebSocket

```typescript
app.get('/ag-ui/websocket', upgradeWebSocket((c) => ({
  onOpen: (evt, ws) => {
    const clientId = generateClientId();
    eventBus.addConnection(clientId, {
      clientId,
      type: 'websocket',
      ws,
      filters: {},
      created_at: new Date()
    });
  },

  onMessage: (evt, ws) => {
    // Handle client messages (e.g., filter updates)
    const message = JSON.parse(evt.data);
    if (message.type === 'set_filter') {
      eventBus.updateConnectionFilter(clientId, message.filters);
    }
  },

  onClose: (evt, ws) => {
    eventBus.removeConnection(clientId);
  }
})));
```

## Redis Pub/Sub Integration

```typescript
private async setupRedisSubscription(): Promise<void> {
  await this.redisSubscriber.subscribe('ag-ui:events');

  this.redisSubscriber.on('message', async (channel, message) => {
    const event: AGUIEvent = JSON.parse(message);
    await this.broadcastToConnections(event);
  });
}

async publishEvent(event: AGUIEvent): Promise<void> {
  // Broadcast locally
  await this.broadcastToConnections(event);

  // Broadcast to other instances via Redis
  await this.redisPublisher.publish(
    'ag-ui:events',
    JSON.stringify(event)
  );
}
```

## Event Filtering

Clients can filter events:

```typescript
interface EventFilter {
  agent_id?: string; // Only events from this agent
  event_types?: string[]; // Only these event types
  last_event_id?: string; // Replay from this event
}

private shouldSendToConnection(
  event: AGUIEvent,
  connection: Connection
): boolean {
  const { filters } = connection;

  // Filter by agent_id
  if (filters.agent_id && event.agent_id !== filters.agent_id) {
    return false;
  }

  // Filter by event type
  if (filters.event_types && !filters.event_types.includes(event.type)) {
    return false;
  }

  return true;
}
```

## Event Buffering

Recent events are buffered for reconnection replay:

```typescript
private eventBuffer = new Map<string, AGUIEvent[]>(); // agent_id -> events
private readonly BUFFER_SIZE = 1000;
private readonly BUFFER_TTL = 300000; // 5 minutes

private bufferEvent(event: AGUIEvent): void {
  const { agent_id } = event;

  if (!this.eventBuffer.has(agent_id)) {
    this.eventBuffer.set(agent_id, []);
  }

  const buffer = this.eventBuffer.get(agent_id)!;
  buffer.push(event);

  // Keep only recent events
  if (buffer.length > this.BUFFER_SIZE) {
    buffer.shift();
  }

  // Set TTL for cleanup
  setTimeout(() => this.cleanupBuffer(agent_id), this.BUFFER_TTL);
}

async replayEvents(
  connection: Connection,
  lastEventId: string
): Promise<void> {
  const buffer = this.eventBuffer.get(connection.filters.agent_id || '');
  if (!buffer) return;

  const startIndex = buffer.findIndex(e => e.event_id === lastEventId);
  if (startIndex === -1) return;

  const eventsToReplay = buffer.slice(startIndex + 1);

  for (const event of eventsToReplay) {
    await this.sendToConnection(connection, event);
  }
}
```

## Performance Targets

- **Event Latency**: <50ms from publish to delivery
- **Concurrent Connections**: 1000+ per instance
- **Throughput**: 10,000+ events/second across all connections
- **Redis Pub/Sub Overhead**: <10ms

## Connection Limits

```typescript
private readonly MAX_CONNECTIONS_PER_IP = 10;
private readonly MAX_CONNECTIONS_TOTAL = 1000;

async addConnection(clientId: string, connection: Connection): Promise<void> {
  // Check limits
  const ipConnections = this.getConnectionsByIP(connection.ip);
  if (ipConnections.length >= this.MAX_CONNECTIONS_PER_IP) {
    throw new Error('Too many connections from this IP');
  }

  if (this.connections.size >= this.MAX_CONNECTIONS_TOTAL) {
    throw new Error('Gateway at connection capacity');
  }

  this.connections.set(clientId, connection);
}
```

## Implementation Phase

**Phase 2: Protocol Implementation**

Tasks:
1. Implement SSE connection handling in Hono
2. Add WebSocket support
3. Create EventBusService with connection management
4. Integrate Redis pub/sub for multi-instance
5. Implement event filtering
6. Add event buffering and replay
7. Implement connection limits
8. Write integration tests with mock clients

## Related Documentation

- [AG-UI Protocol](../../protocols/ag-ui/overview.md)
- [Event Catalog](../../protocols/ag-ui/events.md)

## Relationships
- **Parent Nodes:** [core-services/index.md](../index.md)
- **Dependencies:**
  - [infrastructure/redis/](../../infrastructure/redis/) - pub/sub coordination
- **Used By:**
  - [protocols/ag-ui/](../../protocols/ag-ui/) - event streaming endpoints

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created Event Bus overview
