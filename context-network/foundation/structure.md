# Project Structure

## Purpose
This document provides an overview of the project structure, including key elements, their relationships, and the principles guiding their design.

## Classification
- **Domain:** Structure
- **Stability:** Semi-stable
- **Abstraction:** Structural
- **Confidence:** Established

## Content

### Structure Overview

Entanq follows a layered architecture with clear separation of concerns:

```mermaid
flowchart TD
    subgraph "Client Layer"
        WebApps[Web Applications]
        CLITools[CLI Tools]
        OtherAgents[Other Agents]
    end

    subgraph "Gateway Layer"
        subgraph "Protocol Interfaces"
            A2A[A2A Protocol]
            MCP[MCP Protocol]
            AGUI[AG-UI Protocol]
            ANP[ANP Protocol]
        end

        subgraph "Core Services"
            Translation[Translation Engine]
            Registry[Registry & Discovery]
            Orchestration[Orchestration Engine]
            Auth[Authentication Service]
            EventBus[Event Bus]
        end

        subgraph "Infrastructure"
            DB[(PostgreSQL)]
            Cache[(Redis)]
        end
    end

    subgraph "Agent Layer"
        OpenCode[OpenCode Agents]
        OpenAI[OpenAI Agents]
        ACP[IBM ACP Agents]
        Custom[Custom Agents]
    end

    WebApps --> AGUI
    CLITools --> A2A
    OtherAgents --> A2A

    A2A --> Translation
    MCP --> Translation
    AGUI --> EventBus
    ANP --> Registry

    Translation --> Registry
    Translation --> Orchestration
    Orchestration --> Registry

    Registry --> DB
    Auth --> DB
    EventBus --> Cache
    Registry --> Cache

    Translation --> OpenCode
    Translation --> OpenAI
    Translation --> ACP
    Translation --> Custom
```

### Key Elements

#### Standard Protocol Interfaces

**Purpose**: Provide unified APIs that external clients use to interact with the gateway

- **A2A (Agent-to-Agent)**: JSON-RPC 2.0 protocol for agent task delegation and coordination
- **MCP (Model Context Protocol)**: Tool registration and invocation with context management
- **AG-UI (Agent-User Interface)**: Real-time event streams via SSE/WebSocket for UI updates
- **ANP (Agent Network Protocol)**: Decentralized discovery using .well-known and DIDs

Each protocol exposes HTTP endpoints following RESTful patterns (except A2A which uses JSON-RPC over HTTP).

#### Translation Engine

**Purpose**: Convert messages between native agent protocols and standard protocols

- **Translation Registry**: Maps protocol pairs to translator implementations
- **Protocol Translators**: Stateless converters (e.g., OpenCodeToA2A, OpenAIToMCP)
- **Context Preservation**: Maintains semantic meaning across translations
- **Error Mapping**: Translates errors between protocol-specific formats

Key characteristic: Stateless and extensible through the registry pattern.

#### Registry & Discovery Service

**Purpose**: Maintain a catalog of agents, their capabilities, and tools

- **Agent Registry**: Stores agent metadata (capabilities, endpoints, auth configs)
- **Tool Registry**: Maintains tool definitions from MCP providers
- **Capability Indexing**: Enables fast queries like "find agents with typescript capability"
- **Health Tracking**: Monitors agent availability

Backed by PostgreSQL for persistence and Redis for query caching.

#### Orchestration Engine

**Purpose**: Coordinate multi-agent workflows and task delegation

- **Workflow Planner**: Breaks complex tasks into sub-tasks
- **Agent Selection**: Chooses appropriate agents based on capabilities
- **Task Execution**: Manages task lifecycle (pending → running → completed/failed)
- **Context Management**: Maintains workflow state across multiple agent interactions

Composes with Translation Engine to communicate with selected agents.

#### Authentication Service

**Purpose**: Verify client and agent identities

- **API Key Management**: Issue and validate API keys
- **JWT Handling**: Generate and verify JWT tokens for session-based auth
- **Agent Identity**: Verify agent registrations
- **Rate Limiting**: Enforce per-key rate limits via Redis

#### Event Bus

**Purpose**: Distribute real-time events to connected AG-UI clients

- **SSE Streams**: Server-sent events for browser clients
- **WebSocket Fallback**: For environments where SSE isn't suitable
- **Pub/Sub**: Redis-backed pub/sub for multi-instance deployments
- **Event Types**: Agent thinking, state updates, user interactions

### Element Interactions

**Request Flow Example (A2A Task Execution):**

1. Client sends A2A task request to `/a2a/task`
2. Authentication middleware validates JWT/API key
3. A2A router receives validated request
4. Orchestration Service queries Registry for agents with required capabilities
5. Orchestration selects agent, Translation Engine converts A2A → native protocol
6. Translation Engine sends translated request to target agent's endpoint
7. Agent responds in native protocol
8. Translation Engine converts response back to A2A format
9. Response returned to client

**Agent Registration Flow:**

1. Agent POSTs AgentCard to `/a2a/register`
2. Registry Service validates agent metadata
3. Registry stores agent in PostgreSQL
4. Registry indexes capabilities in memory and Redis
5. Agent receives unique agent_id
6. Agent becomes discoverable via `/a2a/discover`

**Real-time UI Updates:**

1. Web client connects to `/ag-ui/events` (SSE)
2. Event Bus adds client to subscriber list
3. Agent publishes state update via `/ag-ui/state`
4. Event Bus broadcasts to all subscribed clients
5. Clients receive events and update UI

### Tools and Methods

| Area | Tools/Methods | Justification |
|-------|--------------|---------------|
| Web Framework | Hono | Lightweight, fast, modern TypeScript framework with excellent middleware support |
| Validation | Zod | Type-safe schema validation that integrates with TypeScript |
| Database | PostgreSQL 16+ | JSONB support for flexible agent metadata, mature and reliable |
| ORM | Drizzle | Type-safe, lightweight ORM with good PostgreSQL support |
| Caching | Redis 7+ | Fast in-memory cache for sessions, rate limiting, and pub/sub |
| Logging | Pino | High-performance structured logging |
| Observability | OpenTelemetry | Standard instrumentation for tracing and metrics |
| Authentication | jose | JWT handling library, lightweight and secure |
| Testing | Vitest | Fast, modern test runner with TypeScript support |
| Containerization | Docker + Compose | Standard container runtime for development and deployment |

### Success Criteria

#### Quality
- **Input Validation**: All endpoints use Zod schemas to validate requests at the boundary
- **Type Safety**: Full TypeScript coverage with strict mode enabled
- **Test Coverage**: Unit tests for all translation logic and service methods
- **Code Reviews**: All changes reviewed before merge

The layered architecture with clear service boundaries enables isolated testing and validation.

#### Scalability
- **Horizontal Scaling**: Stateless services enable multiple gateway instances behind a load balancer
- **Database Optimization**: Capability indexing and query caching via Redis
- **Connection Pooling**: PostgreSQL connection pooling prevents connection exhaustion
- **Pagination**: Discovery and query endpoints support pagination for large result sets

The separation of stateless (Translation, Orchestration) from stateful (Registry via DB) services enables independent scaling.

#### Security
- **Authentication Layers**: JWT/API key at gateway, agent-specific auth for backend communication
- **Rate Limiting**: Redis-backed rate limiting per API key
- **Input Sanitization**: Zod validation prevents injection attacks
- **Network Isolation**: Agents communicate only through gateway, not directly
- **Audit Logging**: Security events logged for analysis

The gateway acts as a security perimeter, controlling all agent communication.

#### Reliability
- **Error Handling**: Structured error codes and messages for debugging
- **Health Checks**: `/health` endpoint monitors database and Redis connectivity
- **Graceful Degradation**: Circuit breakers for failing agents
- **Retry Logic**: Automatic retries with exponential backoff for transient failures
- **Monitoring**: OpenTelemetry tracing tracks requests through the system

The service composition pattern enables fallback and retry strategies.

#### Maintainability
- **Clear Boundaries**: Each service has a single, well-defined responsibility
- **Dependency Injection**: Services composed via constructor injection, enabling testing
- **Consistent Structure**: Routers → Services → Models pattern throughout
- **Documentation**: OpenAPI specs generated from Zod schemas
- **Type Safety**: TypeScript prevents entire classes of runtime errors

The modular architecture allows changes to one service without cascading impacts.

### Implementation Approach

The project follows a phased implementation approach:

```mermaid
flowchart LR
    Phase1[Phase 1:<br/>Core Infrastructure] --> Phase2[Phase 2:<br/>Protocol Implementation]
    Phase2 --> Phase3[Phase 3:<br/>Translation Layer]
    Phase3 --> Phase4[Phase 4:<br/>Orchestration]
    Phase4 --> Phase5[Phase 5:<br/>Production Features]
```

**Phase 1 - Core Infrastructure**: Foundation setup (project, database, base services, authentication)

**Phase 2 - Protocol Implementation**: Standard protocol endpoints (A2A, MCP, AG-UI, ANP)

**Phase 3 - Translation Layer**: Native protocol support (OpenCode, OpenAI, IBM ACP translators)

**Phase 4 - Orchestration**: Multi-agent workflows and intelligent agent selection

**Phase 5 - Production Features**: Monitoring, security hardening, comprehensive documentation

Each phase builds on the previous, with integration testing after each phase completion.

See [planning/roadmap.md](../planning/roadmap.md) for detailed phase breakdown.

### Future Evolution

**Version 1.1** (Planned)
- OpenAI Agent Protocol translator
- Advanced workflow orchestration (parallel execution, conditional branching)
- Kubernetes deployment manifests
- Prometheus metrics exporter

**Version 2.0** (Future)
- Multi-region/geo-distributed deployment
- Advanced caching strategies (CDN, multi-tier)
- GraphQL API alongside REST/JSON-RPC
- Plugin system for custom protocol translators
- Web-based administrative UI

**Long-term Vision**
- Fully decentralized operation via ANP (no central registry required)
- Agent mesh networking (peer-to-peer communication)
- Agent marketplace integration
- On-chain agent identity and reputation systems

The architecture is designed to evolve from centralized (v1) → federated (v1.x) → decentralized (v2+)

## Relationships
- **Parent Nodes:** [foundation/project_definition.md]
- **Child Nodes:** 
  - [elements/*/structure.md] - details - Element-specific structural details
  - [decisions/*] - justifies - Key decisions that shaped this structure
- **Related Nodes:** 
  - [foundation/principles.md] - guides - Principles that guided structural decisions
  - [connections/dependencies.md] - details - Dependencies between elements
  - [connections/interfaces.md] - specifies - Interfaces between elements

## Navigation Guidance
- **Access Context:** Use this document when needing to understand the overall project structure and design
- **Common Next Steps:** After reviewing this structure, typically explore specific element structures or decision records
- **Related Tasks:** Project design, element development, integration planning
- **Update Patterns:** This document should be updated when there are significant changes to the project structure or methodology

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Populated with Entanq architecture from agent-gateway-design.md
