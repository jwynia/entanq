# Entanq

**Extensible Network for Translating Agent Native Queries**

Entanq is a Universal Agent Gateway that enables seamless communication and collaboration between AI agents using different protocols. It acts as a protocol translation and orchestration service, breaking down silos in the AI agent ecosystem.

## Overview

AI agents today speak different languages—OpenCode, OpenAI's Agent Protocol, IBM's ACP, and countless proprietary formats. Entanq solves this by:

- **Protocol Translation**: Convert between native agent protocols and standardized interfaces
- **Agent Discovery**: Find agents by their capabilities, not just their names
- **Multi-Agent Orchestration**: Coordinate complex workflows across multiple agents
- **Decentralized Communication**: Support both centralized and peer-to-peer agent networks

## Standard Protocols

Entanq exposes four standardized protocols:

1. **A2A (Agent-to-Agent)**: JSON-RPC 2.0 protocol for task delegation and coordination
2. **MCP (Model Context Protocol)**: Tool registration, invocation, and context management
3. **AG-UI (Agent-User Interface)**: Real-time event streaming for interactive UIs
4. **ANP (Agent Network Protocol)**: Decentralized discovery using .well-known and DIDs

## Current Status

**Phase**: Planning & Architecture
**Version**: 0.1.0 (Pre-release)

The project architecture is fully designed and documented in the context network. Implementation will follow a 5-phase approach:

1. **Phase 1**: Core Infrastructure (database, authentication, base services)
2. **Phase 2**: Protocol Implementation (A2A, MCP, AG-UI, ANP endpoints)
3. **Phase 3**: Translation Layer (OpenCode, OpenAI, IBM ACP translators)
4. **Phase 4**: Orchestration (multi-agent workflows)
5. **Phase 5**: Production Features (monitoring, security, documentation)

**Estimated Timeline**: 190 days (~6.3 months)

## Documentation

Comprehensive documentation is maintained in the [context network](./context-network/):

- **[Project Definition](./context-network/foundation/project_definition.md)**: Vision, objectives, and scope
- **[Architecture](./context-network/foundation/structure.md)**: System design and components
- **[Protocols](./context-network/elements/protocols/)**: Detailed protocol specifications
- **[Core Services](./context-network/elements/core-services/)**: Service architecture and design
- **[Roadmap](./context-network/planning/roadmap.md)**: Implementation plan and timeline

## Getting Started

### For Contributors

This project uses a [context network](https://jwynia.github.io/context-networks/) for AI agent collaboration. If you're using an LLM coding assistant (Cursor, Cline, etc.):

1. Review [CLAUDE.md](./CLAUDE.md) for agent collaboration guidelines
2. Start with the [context network discovery guide](./context-network/discovery.md)
3. Use planning mode to understand the architecture before making changes
4. Follow the phase-based implementation plan in the roadmap

### For Agent Developers

Want to integrate your agent with Entanq? Check out:

- [Protocol Selection Guide](./context-network/elements/protocols/index.md#protocol-selection-guide)
- [A2A Protocol Specification](./context-network/elements/protocols/a2a/overview.md)
- [MCP Protocol Specification](./context-network/elements/protocols/mcp/overview.md)

## Technology Stack

- **Language**: TypeScript
- **Framework**: Hono (lightweight, fast web framework)
- **Database**: PostgreSQL 16+ (with JSONB support)
- **Cache**: Redis 7+ (sessions, rate limiting, pub/sub)
- **ORM**: Drizzle
- **Validation**: Zod
- **Testing**: Vitest
- **Observability**: OpenTelemetry, Pino
- **Deployment**: Docker, Docker Compose (Kubernetes planned for v1.1)

## Project Principles

Entanq is guided by four core values:

1. **Interoperability**: Break down silos between AI agent ecosystems
2. **Openness**: Use open standards, document clearly, enable community participation
3. **Reliability**: Build trustworthy infrastructure with proper error handling and monitoring
4. **Developer Experience**: Make integration easy with clear docs and sensible defaults

See [design principles](./context-network/foundation/principles.md) for complete details.

## Use Cases

- **Multi-Agent Development**: Coordinate specialized agents (frontend, backend, testing, deployment)
- **Tool Sharing**: Register tools once, use them across any agent via MCP
- **Agent Discovery**: Find the right agent for a task based on capabilities
- **Protocol Migration**: Gradually migrate from proprietary protocols to open standards
- **Federated Networks**: Build decentralized agent networks with ANP

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Client Layer                        │
│              (Web Apps, CLI Tools, Agents)              │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼ Standard Protocols (A2A, MCP, AG-UI, ANP)
┌─────────────────────────────────────────────────────────┐
│              Universal Agent Gateway (Entanq)           │
│                                                         │
│  Protocol Interfaces → Translation Engine →            │
│  Registry & Discovery → Orchestration Engine           │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼ Native Protocols
┌─────────────────────────────────────────────────────────┐
│                     Agent Layer                         │
│  OpenCode | OpenAI | IBM ACP | Custom Agents           │
└─────────────────────────────────────────────────────────┘
```

See [architecture documentation](./context-network/foundation/structure.md) for detailed diagrams and component descriptions.

## Contributing

We welcome contributions! Before starting:

1. Read the [project definition](./context-network/foundation/project_definition.md) to understand our vision
2. Review the [roadmap](./context-network/planning/roadmap.md) to see what's planned
3. Check the [principles](./context-network/foundation/principles.md) that guide our decisions
4. If using AI agents for development, follow the guidelines in [CLAUDE.md](./CLAUDE.md)

## Community

- **Issues**: Report bugs or request features via GitHub Issues
- **Discussions**: Join conversations about agent interoperability
- **Documentation**: Help improve docs in the context network

## Roadmap

**v1.0** (Target: Q2 2025)
- Core 4 protocols (A2A, MCP, AG-UI, ANP)
- Translation for OpenCode, OpenAI, IBM ACP
- Basic multi-agent orchestration
- Docker deployment

**v1.1** (Post-MVP)
- Kubernetes deployment
- Advanced orchestration (parallel, conditional)
- Additional protocol translators

**v2.0** (Future)
- Multi-region deployment
- Plugin system for custom translators
- Full decentralized operation

See [detailed roadmap](./context-network/planning/roadmap.md).

## License

MIT License - see [LICENSE](./LICENSE) for details.

## Acknowledgments

This project uses a [context network](https://jwynia.github.io/context-networks/) for AI-agent collaboration, enabling systematic documentation and knowledge management throughout development.

Built with the assistance of Claude Code and other AI development tools.