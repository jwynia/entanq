# Core Services

## Purpose
This section documents the five core services that implement Entanq's gateway functionality.

## Classification
- **Domain:** Elements - Core Services
- **Stability:** Semi-stable
- **Abstraction:** Structural
- **Confidence:** Established

## Overview

Entanq's core functionality is implemented through five independent, composable services:

1. **[Registry & Discovery](registry/overview.md)**: Agent and tool catalog with capability-based search
2. **[Translation Engine](translation/overview.md)**: Protocol conversion between native and standard formats
3. **[Orchestration Engine](orchestration/overview.md)**: Multi-agent workflow coordination
4. **[Authentication Service](authentication/overview.md)**: Identity verification and access control
5. **[Event Bus](event-bus/overview.md)**: Real-time event distribution for AG-UI

## Service Architecture

```mermaid
flowchart TD
    subgraph "Request Path"
        Protocols[Protocol Interfaces]
        Auth[Authentication Service]
        Translation[Translation Engine]
        Orchestration[Orchestration Engine]
        Registry[Registry Service]
    end

    subgraph "Storage"
        DB[(PostgreSQL)]
        Cache[(Redis)]
    end

    subgraph "Event Path"
        EventBus[Event Bus]
    end

    Protocols --> Auth
    Auth --> Translation
    Auth --> EventBus
    Translation --> Registry
    Translation --> Orchestration
    Orchestration --> Registry

    Registry --> DB
    Registry --> Cache
    Auth --> DB
    EventBus --> Cache
```

## Service Comparison

| Service | Primary Function | Stateful | Dependencies |
|---------|-----------------|----------|--------------|
| Registry | Agent/tool catalog | Yes (DB) | PostgreSQL, Redis |
| Translation | Protocol conversion | No | Registry |
| Orchestration | Workflow management | Yes (tasks) | Registry, Translation |
| Authentication | Identity verification | Yes (sessions) | PostgreSQL, Redis |
| Event Bus | Event distribution | Yes (connections) | Redis |

## Service Responsibilities

### Registry & Discovery
- Store agent metadata (capabilities, endpoints, auth)
- Index capabilities for fast queries
- Maintain tool definitions from MCP
- Track agent health and availability
- Provide discovery APIs

### Translation Engine
- Convert between protocol formats
- Preserve context across translations
- Map error codes between protocols
- Maintain translation registry
- Handle protocol versioning

### Orchestration Engine
- Plan multi-step workflows
- Select agents by capability
- Manage task lifecycle
- Update workflow context
- Handle task failures and retries

### Authentication Service
- Issue and validate JWT tokens
- Manage API keys
- Verify agent identities
- Enforce rate limits
- Audit security events

### Event Bus
- Maintain SSE/WebSocket connections
- Broadcast events to subscribers
- Distribute across gateway instances (via Redis pub/sub)
- Handle connection lifecycle
- Buffer events for reliability

## Service Interactions

### Typical Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant Auth
    participant Translation
    participant Registry
    participant Orchestration
    participant Agent

    Client->>Auth: Request with credentials
    Auth->>Auth: Validate & create session
    Auth-->>Translation: Authenticated request

    Translation->>Registry: Discover agents
    Registry-->>Translation: Agent list

    Translation->>Orchestration: Execute workflow
    Orchestration->>Translation: Translate for agent
    Translation->>Agent: Native protocol request
    Agent-->>Translation: Native response
    Translation->>Orchestration: Translated response
    Orchestration-->>Client: Final result
```

## Service Composition Patterns

### Dependency Injection

Services are composed via constructor injection:

```typescript
class OrchestrationService {
  constructor(
    private registry: RegistryService,
    private translation: TranslationService
  ) {}
}

// App initialization
const registry = new RegistryService(db, cache);
const translation = new TranslationService();
const orchestration = new OrchestrationService(registry, translation);
```

### Service Interfaces

Each service exposes a clear interface:

```typescript
interface IRegistryService {
  registerAgent(agent: Agent): Promise<string>;
  discoverAgents(criteria: DiscoveryCriteria): Promise<Agent[]>;
  getAgent(agentId: string): Promise<Agent | null>;
}
```

## Implementation Status

| Service | Status | Implementation Phase | Priority |
|---------|--------|---------------------|----------|
| Registry | Planned | Phase 1 | P1 |
| Authentication | Planned | Phase 1 | P1 |
| Translation | Planned | Phase 3 | P2 |
| Orchestration | Planned | Phase 4 | P3 |
| Event Bus | Planned | Phase 2 | P2 |

## Design Principles

All core services follow these principles:

1. **Single Responsibility**: Each service has one clear purpose
2. **Stateless Where Possible**: State isolated to databases, not service instances
3. **Testable**: Services are unit testable in isolation
4. **Composable**: Services work together through clear interfaces
5. **Independent**: Services can be updated without affecting others

## Related Documentation

- [Service Implementation Guide](../../processes/creation.md)
- [Service Dependencies](../../connections/dependencies.md)
- [Service Interfaces](../../connections/interfaces.md)
- [Architecture Overview](../../foundation/structure.md)

## Relationships
- **Parent Nodes:** [elements/README.md](../README.md)
- **Child Nodes:**
  - [registry/overview.md](registry/overview.md)
  - [translation/overview.md](translation/overview.md)
  - [orchestration/overview.md](orchestration/overview.md)
  - [authentication/overview.md](authentication/overview.md)
  - [event-bus/overview.md](event-bus/overview.md)
- **Related Nodes:**
  - [protocols/](../protocols/) - use these services
  - [infrastructure/](../infrastructure/) - services depend on infrastructure
  - [connections/dependencies.md](../../connections/dependencies.md) - service dependencies

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created core services index with overview of all five services
