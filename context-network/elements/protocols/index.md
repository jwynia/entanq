# Protocols

## Purpose
This section documents the four standard protocols that Entanq exposes for agent communication and coordination.

## Classification
- **Domain:** Elements - Protocols
- **Stability:** Semi-stable
- **Abstraction:** Structural
- **Confidence:** Established

## Overview

Entanq provides four standardized protocol interfaces that enable heterogeneous AI agents to communicate and collaborate:

1. **[A2A (Agent-to-Agent)](a2a/overview.md)**: JSON-RPC 2.0 protocol for task delegation and agent coordination
2. **[MCP (Model Context Protocol)](mcp/overview.md)**: Tool registration, invocation, and context management
3. **[AG-UI (Agent-User Interface)](ag-ui/overview.md)**: Real-time event streaming for user interfaces via SSE/WebSocket
4. **[ANP (Agent Network Protocol)](anp/overview.md)**: Decentralized agent discovery using .well-known and DIDs

## Protocol Comparison

| Aspect | A2A | MCP | AG-UI | ANP |
|--------|-----|-----|-------|-----|
| **Primary Use** | Agent-to-agent tasks | Tool invocation | UI updates | Agent discovery |
| **Transport** | HTTP + JSON-RPC | HTTP REST | SSE/WebSocket | HTTP REST |
| **Pattern** | Request-response | Request-response | Event streaming | Discovery |
| **State** | Stateless | Contextual | Session-based | Stateless |
| **Auth** | JWT/API Key | JWT/API Key | JWT/API Key | Optional |

## Protocol Selection Guide

**Use A2A when:**
- Delegating tasks between agents
- Coordinating multi-agent workflows
- Querying agent capabilities
- Managing task lifecycle

**Use MCP when:**
- Registering tools for agent use
- Invoking specific functions/tools
- Managing execution context
- Sharing tool catalogs

**Use AG-UI when:**
- Building interactive user interfaces
- Streaming agent thought processes
- Real-time progress updates
- User interaction collection

**Use ANP when:**
- Discovering agents in a network
- Decentralized agent registration
- Peer-to-peer agent communication
- Building federated agent networks

## Implementation Status

| Protocol | Status | Version | Implementation Phase |
|----------|--------|---------|---------------------|
| A2A | Planned | 1.0 | Phase 2 |
| MCP | Planned | 1.0 | Phase 2 |
| AG-UI | Planned | 1.0 | Phase 2 |
| ANP | Planned | 1.0 (basic) | Phase 2 |

## Related Documentation

- [Protocol Implementation Guide](../../processes/creation.md)
- [Translation Layer](../core-services/translation/overview.md)
- [API Specifications](../../technical/api-specs/)
- [Protocol Principles](../../foundation/principles.md)

## Relationships
- **Parent Nodes:** [elements/README.md](../README.md)
- **Child Nodes:**
  - [a2a/overview.md](a2a/overview.md)
  - [mcp/overview.md](mcp/overview.md)
  - [ag-ui/overview.md](ag-ui/overview.md)
  - [anp/overview.md](anp/overview.md)
- **Related Nodes:**
  - [core-services/translation/](../core-services/translation/) - implements protocol translation
  - [connections/interfaces.md](../../connections/interfaces.md) - specifies protocol interfaces

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created protocols index with overview of all four standard protocols
