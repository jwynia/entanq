# Project Definition: Entanq

## Purpose
This document defines the core purpose, goals, and scope of the Entanq project.

## Classification
- **Domain:** Core Concept
- **Stability:** Static
- **Abstraction:** Conceptual
- **Confidence:** Established

## Content

### Project Overview

**Name:** Entanq (Extensible Network for Translating Agent Native Queries)

**Purpose:** A Universal Agent Gateway (UAG) that acts as a protocol translation and orchestration service, unifying heterogeneous AI agent ecosystems through standardized communication interfaces.

**Description:** Entanq enables agents using different protocols (OpenCode, OpenAI, IBM ACP, proprietary systems) to discover, communicate, and collaborate through four standard protocols: A2A (Agent-to-Agent), MCP (Model Context Protocol), AG-UI (Agent-User Interface), and ANP (Agent Network Protocol). It serves as a central hub that translates between native agent protocols and provides orchestration capabilities for multi-agent workflows.

### Vision Statement

To create a universal communication layer that enables seamless collaboration between AI agents regardless of their native protocols, breaking down silos in the AI agent ecosystem and enabling complex multi-agent workflows.

### Mission Statement

Entanq provides protocol translation, agent discovery, and workflow orchestration services for AI agents and their users. By abstracting away protocol differences and providing standardized interfaces, Entanq enables developers to build interoperable agent systems without being locked into specific platforms or protocols.

### Project Objectives

1. **Enable Protocol Interoperability**: Translate between native agent protocols (OpenCode, OpenAI, etc.) and standardized protocols (A2A, MCP, AG-UI, ANP)
2. **Facilitate Agent Discovery**: Provide a registry and discovery service where agents can find each other based on capabilities
3. **Orchestrate Multi-Agent Workflows**: Enable complex workflows that span multiple agents with different capabilities
4. **Ensure Production Readiness**: Build a scalable, secure, and observable system suitable for production deployments

### Success Criteria

1. **Protocol Coverage**: Successfully translate between at least 3 major agent protocols (OpenCode, OpenAI, IBM ACP) and all 4 standard protocols
2. **Performance**: Handle agent communication with <100ms translation overhead for typical requests
3. **Scalability**: Support registration and discovery of 1000+ agents with sub-second query times
4. **Reliability**: Achieve 99.9% uptime in production deployments with proper error handling and fallback mechanisms
5. **Adoption**: Enable at least 3 different types of agents to successfully collaborate through the gateway

### Project Scope

#### In Scope

- **Protocol Translation**: A2A, MCP, AG-UI, ANP standard protocols
- **Native Protocol Support**: OpenCode, OpenAI Agent Protocol, IBM ACP (v1)
- **Core Services**: Agent registry, discovery, translation engine, orchestration
- **Infrastructure**: PostgreSQL database, Redis cache, Docker containerization
- **Authentication**: API key and JWT-based authentication
- **Basic Monitoring**: Health checks, logging, and OpenTelemetry instrumentation
- **Development Tools**: Docker Compose for local development
- **Documentation**: API documentation, deployment guides, integration examples

#### Out of Scope (for v1.0)

- Decentralized identity (DID) full implementation (ANP v1 basic only)
- GraphQL API (REST/JSON-RPC only for v1)
- Multi-region/geo-distributed deployment
- Advanced caching strategies
- Plugin system for custom translators (v2.0 feature)
- Kubernetes deployment manifests (v1.1 feature)
- Web-based administrative UI
- Agent performance analytics and dashboards
- Billing/metering system

### Stakeholders

| Role | Responsibilities | Representative(s) |
|------|-----------------|-------------------|
| Project Owner | Strategic direction, requirements, funding decisions | TBD |
| Development Team | Implementation, testing, documentation | AI Agents + Human Developers |
| Agent Developers | Integration, feedback on API usability | Community Contributors |
| DevOps/Infrastructure | Deployment, monitoring, operational support | TBD |

### Timeline

See [planning/roadmap.md](../planning/roadmap.md) for detailed timeline.

| Phase | Target Completion | Description |
|-----------|------------|-------------|
| Phase 1: Core Infrastructure | TBD | Project setup, database, base services |
| Phase 2: Protocol Implementation | TBD | A2A, MCP, AG-UI, ANP endpoints |
| Phase 3: Translation Layer | TBD | Protocol translators and integration |
| Phase 4: Orchestration | TBD | Workflow engine and agent selection |
| Phase 5: Production Features | TBD | Monitoring, security, documentation |

### Technology Constraints

- **Programming Language**: TypeScript/Node.js (for consistency with target ecosystem)
- **Web Framework**: Hono (lightweight, modern, fast)
- **Database**: PostgreSQL 16+ (JSONB support required)
- **Cache**: Redis 7+ (for session management and rate limiting)
- **Container Runtime**: Docker 24+ with compose support
- **Deployment Target**: Docker containers on Linux (initial), Kubernetes (v1.1+)

### Assumptions

1. AI agents can expose HTTP endpoints for communication
2. Agents can provide metadata about their capabilities
3. Network connectivity exists between the gateway and all registered agents
4. PostgreSQL and Redis infrastructure can be provided/deployed
5. Most agent communication follows request-response patterns
6. Agent developers are willing to adopt standardized protocols

### Risks

| Risk | Impact | Likelihood | Mitigation Strategy |
|------|--------|------------|---------------------|
| Protocol evolution breaking compatibility | High | Medium | Version all protocols, maintain backward compatibility |
| Performance bottleneck in translation layer | High | Medium | Implement caching, optimize hot paths, profile regularly |
| Agent discovery becoming slow at scale | Medium | Medium | Index capabilities properly, implement pagination |
| Security vulnerabilities in protocol handling | High | Low | Input validation, rate limiting, security audits |
| Lack of adoption by agent developers | High | Medium | Provide excellent docs, examples, and integration tooling |
| Database becoming a single point of failure | High | Low | Implement connection pooling, monitoring, backup strategies |

## Relationships
- **Parent Nodes:** None
- **Child Nodes:** 
  - [foundation/structure.md] - implements - Structural implementation of project goals
  - [foundation/principles.md] - guides - Principles that guide project execution
- **Related Nodes:** 
  - [planning/roadmap.md] - details - Specific implementation plan for project goals
  - [planning/milestones.md] - schedules - Timeline for achieving project objectives

## Navigation Guidance
- **Access Context:** Use this document when needing to understand the fundamental purpose and scope of the project
- **Common Next Steps:** After reviewing this definition, typically explore structure.md or principles.md
- **Related Tasks:** Strategic planning, scope definition, stakeholder communication
- **Update Patterns:** This document should be updated when there are fundamental changes to project direction or scope

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Populated with Entanq-specific project definition from agent-gateway-design.md
