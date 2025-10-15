# Project Principles

## Purpose
This document outlines the core principles and standards that guide decision-making and development across the project.

## Classification
- **Domain:** Core Concept
- **Stability:** Static
- **Abstraction:** Conceptual
- **Confidence:** Established

## Content

### Core Values

The fundamental values that guide Entanq's development and operation:

1. **Interoperability**
   Breaking down silos between AI agent ecosystems by enabling seamless communication regardless of native protocols. No agent should be isolated due to protocol differences.

2. **Openness**
   Using open standards, documenting protocols clearly, and enabling community participation. The gateway itself should not become a proprietary lock-in.

3. **Reliability**
   Ensuring the gateway is a trustworthy infrastructure component with proper error handling, monitoring, and fallback mechanisms. Agent developers should confidently build on top of Entanq.

4. **Developer Experience**
   Prioritizing ease of integration, clear documentation, and sensible defaults. If agents struggle to integrate, the gateway has failed its mission.

### Design Principles

Core principles that guide architectural and implementation decisions:

1. **Protocol Agnosticism**
   The gateway should treat all protocols equally, with no preferential treatment. New protocols should be addable without restructuring the core system.

   *Example:* The translation layer uses a registry pattern where translators register support for protocol pairs, making the system extensible without modifying core routing logic.

2. **Context Preservation**
   When translating between protocols, preserve as much semantic meaning as possible. Information loss should be minimized and clearly documented when unavoidable.

   *Example:* OpenCode session context (files, session_id) is preserved in the translated A2A message context object, even though A2A doesn't natively have "sessions".

3. **Stateless Translation**
   Protocol translation should be stateless where possible. State management belongs in dedicated services (Registry, Session), not scattered through translators.

   *Example:* Translators are pure functions from one protocol format to another; they don't maintain state about ongoing conversations.

4. **Service Composition**
   Build the system from small, focused services with clear responsibilities. Each service should do one thing well and compose with others.

   *Example:* RegistryService manages agent metadata, TranslationService handles protocol conversion, OrchestrationService coordinates workflows - each independent and testable.

5. **Fail-Fast with Clear Errors**
   Validate inputs early, fail quickly with descriptive errors. Don't let invalid data propagate through the system.

   *Example:* Use Zod schemas at API boundaries to validate and reject malformed requests immediately with clear error messages.

### Standards and Guidelines

#### Quality Standards

- **Test Coverage**: All translation logic must have unit tests covering success and error cases
- **Input Validation**: All API endpoints must validate inputs using schema validators (Zod)
- **Error Handling**: All errors must include error codes, messages, and context for debugging
- **Documentation**: All public APIs must have OpenAPI/JSON Schema documentation
- **Code Review**: All changes require review for security, performance, and correctness

#### Structural Standards

- **File Organization**: Follow Hono best practices with routers, services, and models separated
- **Naming Conventions**: Use TypeScript conventions (camelCase for functions/variables, PascalCase for types/classes)
- **Module Size**: Keep individual files under 300 lines; split larger files into submodules
- **Dependency Direction**: Services depend on models/types, routers depend on services, no circular dependencies

#### Safety and Security Standards

- **Authentication Required**: All non-health-check endpoints require authentication (API key or JWT)
- **Rate Limiting**: All endpoints must be rate-limited to prevent abuse
- **Input Sanitization**: All user inputs must be sanitized to prevent injection attacks
- **Secrets Management**: No secrets in code or logs; use environment variables and secret stores
- **Audit Logging**: Security-relevant operations (auth failures, agent registration) must be logged
- **Network Isolation**: Agent containers should communicate only through the gateway, not directly

#### Performance and Efficiency Standards

- **Translation Overhead**: Target <100ms overhead for protocol translation
- **Database Query Time**: Target <50ms for typical registry queries
- **Connection Pooling**: Use connection pooling for database and Redis
- **Lazy Loading**: Load large data (agent metadata, tool definitions) on-demand, not upfront
- **Caching Strategy**: Cache frequently accessed data (agent capabilities, tool schemas) in Redis

### Process Principles

Principles that guide development and operational processes:

1. **Phase-Based Development**
   Implement the system in phases (Core Infrastructure → Protocols → Translation → Orchestration → Production). Complete each phase before moving to the next.

2. **Integration Testing Early**
   Test protocol integrations as soon as translators are implemented. Don't wait until "everything is done" to test end-to-end.

3. **Document as You Build**
   Update API documentation, examples, and integration guides concurrently with implementation. Documentation debt compounds quickly.

4. **Monitor from Day One**
   Add logging, metrics, and health checks during initial implementation, not as an afterthought.

### Decision-Making Framework

When making decisions in the Entanq project, evaluate options against these criteria:

#### Decision Criteria

- **Alignment with Core Values**: Does this support interoperability, openness, reliability, and developer experience?
- **Protocol Neutrality**: Does this favor any protocol over others, or remain agnostic?
- **Extensibility**: Will this make it easier or harder to add new protocols/translators later?
- **Operational Complexity**: How much operational overhead does this add for deployers?
- **Performance Impact**: What is the impact on translation overhead and throughput?
- **Security Posture**: Does this introduce new attack vectors or security concerns?

#### Trade-off Considerations

- **Flexibility vs Simplicity**: More configuration options increase complexity; prefer sensible defaults
- **Performance vs Observability**: Detailed logging/metrics add overhead; balance based on criticality
- **Feature Completeness vs Time-to-Market**: v1.0 focuses on core use cases; defer nice-to-haves to v1.1+
- **Standardization vs Pragmatism**: Follow standards where they exist, but don't block on missing standards

### Principle Application

#### When Principles Conflict

1. **Core Values trump convenience**: If a shortcut violates interoperability or openness, don't take it
2. **Security over performance**: If a performance optimization introduces security risks, choose security
3. **Reliability over features**: A stable v1.0 with fewer features beats an unstable v1.0 with more
4. **Developer experience over internal elegance**: If users struggle to integrate, internal code beauty doesn't matter

When conflicts arise:
- Document the conflict explicitly
- Discuss trade-offs with stakeholders
- Record the decision and rationale in [decisions/](../decisions/)
- Re-evaluate periodically as the project evolves

#### Exceptions to Principles

Exceptions may be considered when:
- **Prototyping or experimentation**: Temporarily bypass standards to test ideas (must be marked clearly)
- **Third-party limitations**: External systems don't follow our principles (document workarounds)
- **Performance critical path**: Proven bottleneck requires optimization (measure before optimizing)
- **Backwards compatibility**: Maintaining compatibility with deployed agents (version carefully)

All exceptions must be:
- Documented with rationale
- Marked clearly in code comments
- Tracked for future resolution
- Reviewed periodically

## Relationships
- **Parent Nodes:** [foundation/project_definition.md]
- **Child Nodes:** None
- **Related Nodes:** 
  - [foundation/structure.md] - implements - Project structure implements these principles
  - [processes/creation.md] - guided-by - Creation processes follow these principles
  - [decisions/*] - evaluated-against - Decisions are evaluated against these principles

## Navigation Guidance
- **Access Context:** Use this document when making significant decisions or evaluating options
- **Common Next Steps:** After reviewing principles, typically explore structure.md or specific decision records
- **Related Tasks:** Decision-making, design reviews, code reviews, process definition
- **Update Patterns:** This document should be updated rarely, only when fundamental principles change

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Populated with Entanq design principles extracted from agent-gateway-design.md
