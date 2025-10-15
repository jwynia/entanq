# Project Roadmap

## Purpose
This document outlines the planned development path for the project, including key milestones, features, and timelines.

## Classification
- **Domain:** Planning
- **Stability:** Dynamic
- **Abstraction:** Structural
- **Confidence:** Evolving

## Content

### Roadmap Overview

Entanq follows a 5-phase implementation approach, building from core infrastructure through to production-ready features. Each phase is designed to deliver functional increments that can be tested and validated before moving forward.

```mermaid
gantt
    title Entanq Implementation Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1
    Core Infrastructure      :p1, 2025-01-01, 30d
    section Phase 2
    Protocol Implementation  :p2, after p1, 45d
    section Phase 3
    Translation Layer        :p3, after p2, 40d
    section Phase 4
    Orchestration            :p4, after p3, 35d
    section Phase 5
    Production Features      :p5, after p4, 40d
```

**Total Estimated Duration**: 190 days (~6.3 months)

### Current Phase

**Phase: Planning**
**Status: Not Started**

The project is currently in the planning stage. The architecture has been designed, technical specifications documented, and the implementation roadmap defined. Development will begin with Phase 1: Core Infrastructure.

**Next Steps:**
1. Set up development environment
2. Initialize project repository with TypeScript/Hono boilerplate
3. Configure CI/CD pipeline
4. Begin Phase 1 implementation

### Implementation Phases

#### Phase 1: Core Infrastructure (Priority 1)
- **Timeline:** TBD
- **Duration:** ~30 days
- **Theme:** Foundation setup and base services
- **Key Deliverables:**
  - Hono TypeScript project with build system (tsx, esbuild)
  - PostgreSQL database schema with Drizzle ORM
  - Redis integration for caching and sessions
  - RegistryService with in-memory and DB persistence
  - Authentication middleware with JWT
  - Logging service (Pino) and rate limiting (Redis)
  - Testing framework (Vitest) with initial tests
  - Docker configuration (Dockerfile, docker-compose.yml)
- **Exit Criteria:**
  - All services start successfully in Docker
  - Database migrations run without errors
  - Unit tests pass for core services
  - Health check endpoint returns 200

#### Phase 2: Protocol Implementation (Priority 2)
- **Timeline:** After Phase 1
- **Duration:** ~45 days
- **Theme:** Standard protocol endpoints
- **Key Deliverables:**
  - **A2A Protocol**: Agent registration, discovery, task execution endpoints
  - **MCP Protocol**: Tool registration, invocation, context management
  - **AG-UI Protocol**: SSE event streaming, WebSocket fallback, state management
  - **ANP Protocol**: .well-known endpoints, peer discovery, basic DID support
  - AgentCard generation and parsing
  - JSON-RPC 2.0 message handling (A2A)
  - JSON Schema validation for all endpoints (Zod)
- **Exit Criteria:**
  - All protocol endpoints respond correctly
  - OpenAPI documentation generated
  - Integration tests pass for each protocol
  - Example clients can connect and interact

#### Phase 3: Translation Layer (Priority 3)
- **Timeline:** After Phase 2
- **Duration:** ~40 days
- **Theme:** Native protocol support and translation
- **Key Deliverables:**
  - ProtocolTranslator interface
  - TranslationRegistry with extensibility
  - **OpenCode** ↔ **A2A** translator (bidirectional)
  - **OpenAI** ↔ **MCP** translator (bidirectional)
  - **IBM ACP** ↔ **A2A** translator (bidirectional)
  - Context preservation system
  - Error translation mapping
  - Translation performance profiling
- **Exit Criteria:**
  - All translators have >90% test coverage
  - Translation overhead <100ms
  - End-to-end tests with real OpenCode/OpenAI agents pass
  - Context is preserved correctly across translations

#### Phase 4: Orchestration (Priority 4)
- **Timeline:** After Phase 3
- **Duration:** ~35 days
- **Theme:** Multi-agent workflow coordination
- **Key Deliverables:**
  - WorkflowDefinition parser
  - Task planning algorithm
  - Agent selection with capability matching and load balancing
  - Task lifecycle management (pending → running → completed/failed)
  - Workflow context management
  - Retry and failover mechanisms
  - Parallel task execution
  - Workflow state persistence
- **Exit Criteria:**
  - Multi-agent workflows execute successfully
  - Agent selection chooses optimal agents
  - Failed tasks retry correctly
  - Workflow context is maintained correctly
  - Performance targets met (agent selection <50ms)

#### Phase 5: Production Features (Priority 5)
- **Timeline:** After Phase 4
- **Duration:** ~40 days
- **Theme:** Monitoring, security, and documentation
- **Key Deliverables:**
  - OpenTelemetry tracing integration
  - Metrics collection (request counts, latencies, errors)
  - Advanced health checks (DB, Redis, agent connectivity)
  - OAuth 2.0 support (in addition to JWT/API keys)
  - API key management UI/API
  - Request validation hardening
  - Security audit logging
  - Comprehensive API documentation (OpenAPI/Swagger)
  - Integration examples for each protocol
  - Deployment guide (Docker Compose, environment setup)
  - Load testing suite
- **Exit Criteria:**
  - Monitoring dashboard shows key metrics
  - Security audit passes
  - Documentation is complete and accurate
  - Load tests show system meets performance targets
  - Production deployment guide validated

### Upcoming Milestones

See [milestones.md](milestones.md) for detailed milestone breakdowns.

### Release Strategy

**Versioning**: Semantic Versioning (SemVer) - MAJOR.MINOR.PATCH

**Version 1.0.0** (MVP Release)
- All 5 phases complete
- Core 4 protocols functional (A2A, MCP, AG-UI, ANP)
- OpenCode, OpenAI, IBM ACP translation support
- Basic orchestration
- Docker deployment ready
- Production monitoring and security

**Version 1.1.0** (Planned Post-MVP)
- Advanced workflow orchestration (parallel execution, conditional branching)
- Kubernetes deployment manifests
- Prometheus metrics exporter
- Additional protocol translators

**Version 2.0.0** (Future Vision)
- Multi-region/geo-distributed deployment
- Advanced caching strategies
- GraphQL API alongside REST/JSON-RPC
- Plugin system for custom translators
- Full decentralized operation (ANP enhancements)

**Release Cadence**:
- Major releases: When significant architectural changes occur
- Minor releases: New features, protocol additions (every 2-3 months post-1.0)
- Patch releases: Bug fixes, security updates (as needed)

### Resource Allocation

**Phase 1-2 (Core + Protocols)**: Foundation work, can be done by 1-2 developers with AI agent assistance

**Phase 3 (Translation)**: Requires understanding of multiple agent protocols, 2-3 developers recommended

**Phase 4 (Orchestration)**: Complex logic, 1-2 senior developers

**Phase 5 (Production)**: DevOps + security expertise, 1-2 specialists

**Total Effort Estimate**: ~3-4 developer-months with AI agent assistance

### Risk Assessment

| Risk | Impact | Likelihood | Mitigation Strategy |
|------|--------|------------|---------------------|
| Protocol specification changes | High | Medium | Version all protocols, maintain backward compatibility layers |
| Translation complexity underestimated | High | Medium | Prototype translators early, allocate buffer time in Phase 3 |
| Performance bottlenecks in translation | High | Medium | Profile early and often, implement caching, optimize hot paths |
| Agent adoption challenges | High | Medium | Excellent documentation, examples, integration guides, developer support |
| Security vulnerabilities | High | Low | Security audits, input validation, rate limiting, penetration testing |
| Database scaling issues | Medium | Low | Index optimization, connection pooling, query profiling, caching strategy |
| Multi-instance coordination failures | Medium | Low | Thorough Redis pub/sub testing, fallback mechanisms |
| Third-party protocol changes (OpenCode, OpenAI) | Medium | Medium | Monitor protocol changes, modular translators, version-specific adapters |

### Roadmap Review Process

**Frequency**: End of each phase

**Review Criteria**:
1. Exit criteria met for completed phase
2. Lessons learned and adjustments needed
3. Timeline adjustments based on actual vs. estimated effort
4. Scope changes or feature additions/removals
5. Risk reassessment

**Stakeholders**: Project owner, development team, early adopters (for feedback)

**Adjustments**: Roadmap is a living document; changes documented in this file's change history

## Relationships
- **Parent Nodes:** [foundation/project_definition.md]
- **Child Nodes:** [planning/milestones.md]
- **Related Nodes:** 
  - [foundation/structure.md] - implements - Structure supports roadmap features
  - [processes/creation.md] - executes - Creation processes execute roadmap items

## Navigation Guidance
- **Access Context:** Use this document when planning work, prioritizing features, or communicating timelines
- **Common Next Steps:** After reviewing the roadmap, typically explore specific milestones or feature details
- **Related Tasks:** Sprint planning, resource allocation, stakeholder communication
- **Update Patterns:** This document should be updated quarterly or when significant changes to the plan occur

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Populated with Entanq 5-phase implementation roadmap from design document
