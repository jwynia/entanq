# Registry & Discovery Service

## Purpose
Maintains a catalog of agents, their capabilities, and MCP tools, enabling fast capability-based discovery.

## Classification
- **Domain:** Core Service
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

The Registry Service is the central catalog for all agents and tools in the Entanq network. It provides:

- Agent registration and metadata storage
- Capability indexing for fast queries
- Tool definition registry (MCP)
- Agent health tracking
- Discovery APIs

## Key Responsibilities

1. **Agent Management**: Store agent metadata including capabilities, endpoints, authentication configs
2. **Capability Indexing**: Maintain inverted index (capability → agent_ids) for O(1) lookups
3. **Tool Registry**: Store MCP tool definitions with schemas
4. **Health Monitoring**: Track agent availability and last-seen timestamps
5. **Query API**: Provide discovery endpoints for capability-based search

## Data Model

### Agent Entity

```typescript
interface Agent {
  id: string;
  name: string;
  description: string;
  capabilities: string[];
  protocols: ProtocolType[];
  endpoint: string;
  authentication: AuthConfig;
  metadata: Record<string, unknown>;
  health_status: 'online' | 'offline' | 'degraded';
  created_at: Date;
  updated_at: Date;
  last_seen_at: Date;
}
```

### Tool Entity

```typescript
interface Tool {
  id: string;
  name: string;
  description: string;
  input_schema: JSONSchema;
  output_schema: JSONSchema;
  provider_id: string; // Agent that provides this tool
  capabilities: string[]; // Tool capabilities/tags
  created_at: Date;
}
```

## Core Methods

```typescript
class RegistryService {
  // Agent registration
  async registerAgent(agent: Agent): Promise<string>;
  async updateAgent(agentId: string, updates: Partial<Agent>): Promise<void>;
  async deregisterAgent(agentId: string): Promise<void>;

  // Agent discovery
  async discoverAgents(criteria: DiscoveryCriteria): Promise<Agent[]>;
  async getAgent(agentId: string): Promise<Agent | null>;
  async getActiveAgents(): Promise<Agent[]>;

  // Tool registry
  async registerTool(tool: Tool): Promise<string>;
  async getTool(toolId: string): Promise<Tool | null>;
  async findTools(criteria: ToolCriteria): Promise<Tool[]>;

  // Health tracking
  async updateAgentHealth(agentId: string, status: HealthStatus): Promise<void>;
  async getAgentHealth(agentId: string): Promise<HealthStatus>;
}
```

## Capability Indexing

The registry maintains an in-memory index for fast capability queries:

```typescript
private capabilities = new Map<string, Set<string>>(); // capability -> agent_ids

async indexCapabilities(agent: Agent): Promise<void> {
  for (const capability of agent.capabilities) {
    if (!this.capabilities.has(capability)) {
      this.capabilities.set(capability, new Set());
    }
    this.capabilities.get(capability)!.add(agent.id);
  }
}
```

## Storage Strategy

- **Primary Storage**: PostgreSQL for durability
- **Cache Layer**: Redis for hot data (recently accessed agents, capability index)
- **In-Memory**: Capability index rebuilt on startup

### Cache Keys

```
agent:{agent_id} -> Agent metadata (TTL: 1 hour)
capabilities:{capability} -> Set of agent_ids (TTL: 5 minutes)
tools:{tool_id} -> Tool definition (TTL: 1 hour)
```

## Performance Targets

- **Agent Registration**: <50ms (DB write + cache update)
- **Capability Discovery**: <10ms (cache hit) / <50ms (cache miss)
- **Agent Lookup**: <5ms (cache hit) / <20ms (cache miss)
- **Capacity**: 10,000+ agents, 100,000+ capability mappings

## Implementation Phase

**Phase 1: Core Infrastructure**

Tasks:
1. Define PostgreSQL schema (agents, tools tables)
2. Implement RegistryService class with basic CRUD
3. Add capability indexing (in-memory + Redis)
4. Implement discovery queries
5. Add health tracking mechanism
6. Write unit tests

## Related Documentation

- [Database Schema](../../infrastructure/database/schema.md)
- [Registry API](../../technical/api-specs/registry-api.md)
- [A2A Discovery](../../protocols/a2a/overview.md#discovery)

## Relationships
- **Parent Nodes:** [core-services/index.md](../index.md)
- **Dependencies:**
  - [infrastructure/database/](../../infrastructure/database/) - PostgreSQL storage
  - [infrastructure/redis/](../../infrastructure/redis/) - caching layer
- **Used By:**
  - [core-services/orchestration/](../orchestration/) - for agent selection
  - [core-services/translation/](../translation/) - for agent lookup
  - [protocols/a2a/](../../protocols/a2a/) - discovery endpoints

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created Registry Service overview
