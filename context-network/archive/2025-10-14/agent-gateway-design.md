# Universal Agent Gateway - Technical Design Document

## Executive Summary

The Universal Agent Gateway (UAG) is a protocol translation and orchestration service that unifies heterogeneous AI agent ecosystems through standardized communication interfaces. It acts as a central hub enabling agents using different protocols (OpenCode, OpenAI, proprietary systems) to discover, communicate, and collaborate through four standard protocols: A2A, MCP, AG-UI, and ANP.

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                         │
│  (Web Apps, CLI Tools, Other Agents)                       │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼ Standardized Protocols
┌─────────────────────────────────────────────────────────────┐
│              Universal Agent Gateway (UAG)                  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │            Exposed Protocol Interfaces               │  │
│  │  • A2A (Agent-to-Agent)                             │  │
│  │  • MCP (Model Context Protocol)                     │  │
│  │  • AG-UI (Agent-User Interface)                     │  │
│  │  • ANP (Agent Network Protocol)                     │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Protocol Translation Engine                │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Registry & Discovery                    │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼ Native Protocols
┌─────────────────────────────────────────────────────────────┐
│                      Agent Layer                            │
│  • OpenCode Agents                                         │
│  • OpenAI Agents                                           │
│  • IBM ACP Agents                                          │
│  • Custom/Proprietary Agents                               │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Core Components

- **Protocol Interfaces**: Standardized API endpoints for A2A, MCP, AG-UI, and ANP
- **Translation Engine**: Converts between native agent protocols and standard interfaces
- **Registry Service**: Maintains agent cards, tool metadata, and capability mappings
- **Discovery Service**: Enables agents to find each other by capabilities
- **Orchestration Engine**: Manages multi-agent workflows and task delegation
- **Authentication Service**: Handles API keys, OAuth 2.0, and agent identity verification
- **Event Bus**: Real-time communication via SSE/WebSockets for AG-UI events

## 2. Technology Stack

### 2.1 Core Technologies

```typescript
// Package dependencies
{
  "dependencies": {
    "@hono/hono": "^4.0.0",
    "@hono/zod-validator": "^0.4.0",
    "@hono/node-server": "^1.13.0",
    "zod": "^3.23.0",
    "ws": "^8.18.0",
    "ioredis": "^5.4.0",
    "drizzle-orm": "^0.35.0",
    "postgres": "^3.4.0",
    "@opentelemetry/api": "^1.9.0",
    "pino": "^9.5.0",
    "jose": "^5.9.0"
  }
}
```

### 2.2 Infrastructure Requirements

- **Database**: PostgreSQL 16+ with JSONB support for agent metadata
- **Cache**: Redis 7+ for session management and rate limiting
- **Container Runtime**: Docker 24+ with compose support
- **Network**: Docker network for container-to-container communication

## 3. API Specification

### 3.1 A2A Protocol Endpoints

```typescript
interface A2AEndpoints {
  // Agent registration and discovery
  'GET /.well-known/agent.json': () => AgentCard;
  'POST /a2a/register': (body: AgentCard) => { agent_id: string };
  'GET /a2a/discover': (query: { capabilities?: string[] }) => AgentCard[];
  
  // Task execution
  'POST /a2a/task': (body: A2ATaskRequest) => A2ATaskResponse;
  'GET /a2a/task/:taskId': () => A2ATaskStatus;
  'POST /a2a/task/:taskId/cancel': () => void;
  
  // Message passing
  'POST /a2a/message': (body: A2AMessage) => A2AMessageResponse;
}
```

### 3.2 MCP Protocol Endpoints

```typescript
interface MCPEndpoints {
  // Tool registration
  'POST /mcp/tools/register': (body: ToolDefinition) => { tool_id: string };
  'GET /mcp/tools': () => ToolDefinition[];
  'GET /mcp/tools/:toolId': () => ToolDefinition;
  
  // Tool invocation
  'POST /mcp/tools/:toolId/invoke': (body: ToolInvocation) => ToolResult;
  
  // Context management
  'POST /mcp/context': (body: ContextData) => { context_id: string };
  'GET /mcp/context/:contextId': () => ContextData;
}
```

### 3.3 AG-UI Protocol Endpoints

```typescript
interface AGUIEndpoints {
  // SSE event stream
  'GET /ag-ui/events': () => EventStream<AGUIEvent>;
  
  // UI state management
  'POST /ag-ui/state': (body: UIState) => void;
  'GET /ag-ui/state': () => UIState;
  
  // User interaction
  'POST /ag-ui/interaction': (body: UserInteraction) => AgentResponse;
}
```

### 3.4 ANP Protocol Endpoints

```typescript
interface ANPEndpoints {
  // Decentralized discovery
  'GET /.well-known/agent.jsonld': () => ANPAgentMetadata;
  'POST /anp/peer/announce': (body: PeerAnnouncement) => void;
  'GET /anp/peers': () => PeerInfo[];
  
  // DID management
  'POST /anp/did/create': () => { did: string; keys: KeyPair };
  'POST /anp/did/resolve': (body: { did: string }) => DIDDocument;
}
```

## 4. Data Models

### 4.1 Core Entities

```typescript
// Agent Registry
interface Agent {
  id: string;
  name: string;
  description: string;
  capabilities: string[];
  protocols: ProtocolType[];
  endpoint: string;
  authentication: AuthConfig;
  metadata: Record<string, unknown>;
  created_at: Date;
  updated_at: Date;
}

// Protocol Translation
interface TranslationMapping {
  source_protocol: ProtocolType;
  target_protocol: ProtocolType;
  mapping_rules: MappingRule[];
  context_preservation: ContextRule[];
}

// Task Management
interface Task {
  id: string;
  type: 'a2a_task' | 'workflow' | 'tool_invocation';
  agent_id: string;
  status: 'pending' | 'running' | 'completed' | 'failed';
  input: unknown;
  output?: unknown;
  error?: Error;
  created_at: Date;
  completed_at?: Date;
}

// Session Management
interface Session {
  id: string;
  agent_id: string;
  protocol: ProtocolType;
  context: Record<string, unknown>;
  messages: Message[];
  created_at: Date;
  expires_at: Date;
}
```

### 4.2 Protocol-Specific Models

```typescript
// A2A Protocol
interface A2ATaskRequest {
  task_type: string;
  content: string;
  required_capabilities: string[];
  context?: Record<string, unknown>;
  timeout_ms?: number;
}

// MCP Protocol
interface ToolDefinition {
  name: string;
  description: string;
  input_schema: JSONSchema;
  output_schema: JSONSchema;
  provider_id: string;
}

// AG-UI Protocol
interface AGUIEvent {
  type: AGUIEventType;
  timestamp: number;
  agent_id: string;
  payload: unknown;
}

// ANP Protocol
interface PeerInfo {
  did: string;
  endpoint: string;
  capabilities: string[];
  last_seen: Date;
}
```

## 5. Translation Layer Architecture

### 5.1 Protocol Translator Interface

```typescript
interface ProtocolTranslator<TSource, TTarget> {
  canTranslate(source: ProtocolType, target: ProtocolType): boolean;
  translate(message: TSource): Promise<TTarget>;
  preserveContext(context: Record<string, unknown>): Record<string, unknown>;
  handleError(error: Error): TranslationError;
}
```

### 5.2 OpenCode to A2A Translator

```typescript
class OpenCodeToA2ATranslator implements ProtocolTranslator<OpenCodeMessage, A2AMessage> {
  async translate(openCodeMsg: OpenCodeMessage): Promise<A2AMessage> {
    // Map OpenCode session to A2A task
    return {
      jsonrpc: "2.0",
      method: "task.execute",
      params: {
        task_type: this.mapSessionTypeToTask(openCodeMsg.session_type),
        content: openCodeMsg.prompt,
        context: {
          session_id: openCodeMsg.session_id,
          files: openCodeMsg.files,
          original_protocol: "opencode"
        }
      },
      id: openCodeMsg.message_id
    };
  }
}
```

### 5.3 Translation Registry

```typescript
class TranslationRegistry {
  private translators = new Map<string, ProtocolTranslator<any, any>>();
  
  register(source: ProtocolType, target: ProtocolType, translator: ProtocolTranslator<any, any>) {
    const key = `${source}:${target}`;
    this.translators.set(key, translator);
  }
  
  async translate(source: ProtocolType, target: ProtocolType, message: unknown): Promise<unknown> {
    const key = `${source}:${target}`;
    const translator = this.translators.get(key);
    
    if (!translator) {
      throw new Error(`No translator found for ${source} to ${target}`);
    }
    
    return translator.translate(message);
  }
}
```

## 6. Service Implementation

### 6.1 Main Application Structure

```typescript
// src/app.ts
import { Hono } from 'hono';
import { cors } from 'hono/cors';
import { logger } from 'hono/logger';
import { jwt } from 'hono/jwt';
import { a2aRouter } from './routers/a2a';
import { mcpRouter } from './routers/mcp';
import { aguiRouter } from './routers/agui';
import { anpRouter } from './routers/anp';
import { RegistryService } from './services/registry';
import { TranslationService } from './services/translation';
import { OrchestrationService } from './services/orchestration';

const app = new Hono();

// Middleware
app.use('*', cors());
app.use('*', logger());
app.use('/api/*', jwt({ secret: process.env.JWT_SECRET! }));

// Service initialization
const registry = new RegistryService();
const translation = new TranslationService();
const orchestration = new OrchestrationService(registry, translation);

// Mount protocol routers
app.route('/a2a', a2aRouter);
app.route('/mcp', mcpRouter);
app.route('/ag-ui', aguiRouter);
app.route('/anp', anpRouter);

// Health check
app.get('/health', (c) => c.json({ status: 'healthy' }));

export default app;
```

### 6.2 Registry Service

```typescript
// src/services/registry.ts
export class RegistryService {
  private agents = new Map<string, Agent>();
  private tools = new Map<string, ToolDefinition>();
  private capabilities = new Map<string, Set<string>>(); // capability -> agent_ids
  
  async registerAgent(agent: Agent): Promise<string> {
    this.agents.set(agent.id, agent);
    
    // Index capabilities for discovery
    for (const capability of agent.capabilities) {
      if (!this.capabilities.has(capability)) {
        this.capabilities.set(capability, new Set());
      }
      this.capabilities.get(capability)!.add(agent.id);
    }
    
    await this.persistToDatabase(agent);
    return agent.id;
  }
  
  async discoverAgents(criteria: DiscoveryCriteria): Promise<Agent[]> {
    const matchingAgentIds = new Set<string>();
    
    if (criteria.capabilities) {
      for (const capability of criteria.capabilities) {
        const agentIds = this.capabilities.get(capability);
        if (agentIds) {
          agentIds.forEach(id => matchingAgentIds.add(id));
        }
      }
    }
    
    return Array.from(matchingAgentIds)
      .map(id => this.agents.get(id))
      .filter((agent): agent is Agent => agent !== undefined);
  }
}
```

### 6.3 Translation Service

```typescript
// src/services/translation.ts
export class TranslationService {
  private registry = new TranslationRegistry();
  
  constructor() {
    // Register all translators
    this.registry.register('opencode', 'a2a', new OpenCodeToA2ATranslator());
    this.registry.register('openai', 'mcp', new OpenAIToMCPTranslator());
    this.registry.register('acp', 'a2a', new ACPToA2ATranslator());
    // ... more translators
  }
  
  async translateMessage(
    sourceProtocol: ProtocolType,
    targetProtocol: ProtocolType,
    message: unknown
  ): Promise<unknown> {
    return this.registry.translate(sourceProtocol, targetProtocol, message);
  }
}
```

### 6.4 Orchestration Service

```typescript
// src/services/orchestration.ts
export class OrchestrationService {
  constructor(
    private registry: RegistryService,
    private translation: TranslationService
  ) {}
  
  async executeWorkflow(workflow: WorkflowDefinition): Promise<WorkflowResult> {
    const tasks = this.planTasks(workflow);
    const results: TaskResult[] = [];
    
    for (const task of tasks) {
      // Find suitable agent
      const agents = await this.registry.discoverAgents({
        capabilities: task.required_capabilities
      });
      
      if (agents.length === 0) {
        throw new Error(`No agent found for capabilities: ${task.required_capabilities}`);
      }
      
      // Execute task with first available agent
      const agent = agents[0];
      const result = await this.executeTask(agent, task);
      results.push(result);
      
      // Update context for next task
      this.updateWorkflowContext(workflow, result);
    }
    
    return { workflow_id: workflow.id, results };
  }
  
  private async executeTask(agent: Agent, task: Task): Promise<TaskResult> {
    // Translate task to agent's native protocol
    const translatedRequest = await this.translation.translateMessage(
      'a2a',
      agent.protocols[0],
      task
    );
    
    // Send to agent
    const response = await this.sendToAgent(agent, translatedRequest);
    
    // Translate response back to standard format
    return this.translation.translateMessage(
      agent.protocols[0],
      'a2a',
      response
    );
  }
}
```

## 7. Container Integration

### 7.1 Docker Configuration

```yaml
# docker-compose.yml
version: '3.8'

networks:
  agent-network:
    driver: bridge

volumes:
  postgres-data:
  redis-data:

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: agent_gateway
      POSTGRES_USER: gateway
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - agent-network

  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    networks:
      - agent-network

  agent-gateway:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgresql://gateway:${DB_PASSWORD}@postgres:5432/agent_gateway
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET}
      NODE_ENV: production
    depends_on:
      - postgres
      - redis
    networks:
      - agent-network
```

### 7.2 DevContainer Integration

```json
// Example devcontainer.json modification for agent containers
{
  "name": "Frontend Agent with UAG",
  "image": "mcr.microsoft.com/devcontainers/typescript-node:1-22-bookworm",
  "runArgs": [
    "--network=agent-network"
  ],
  "containerEnv": {
    "AGENT_GATEWAY_URL": "http://agent-gateway:8080",
    "AGENT_ID": "frontend-agent",
    "AGENT_CAPABILITIES": "ui-development,typescript,react"
  },
  "postCreateCommand": "npm install && node register-agent.js"
}
```

## 8. Implementation Tasks for LLM Agents

### Phase 1: Core Infrastructure (Priority 1)

#### Task 1.1: Project Setup
```
- Initialize Hono TypeScript project
- Configure build system (tsx, esbuild)
- Setup testing framework (Vitest)
- Configure linting and formatting (ESLint, Prettier)
- Create Docker configuration
```

#### Task 1.2: Database Schema
```
- Design PostgreSQL schema for agents, tools, tasks
- Implement Drizzle ORM models
- Create migration scripts
- Setup connection pooling
```

#### Task 1.3: Base Service Layer
```
- Implement RegistryService with in-memory and DB persistence
- Create authentication middleware with JWT
- Setup logging service with Pino
- Implement rate limiting with Redis
```

### Phase 2: Protocol Implementation (Priority 2)

#### Task 2.1: A2A Protocol
```
- Implement A2A endpoints (/a2a/*)
- Create AgentCard generation and parsing
- Build JSON-RPC 2.0 message handling
- Implement task management system
```

#### Task 2.2: MCP Protocol
```
- Implement MCP endpoints (/mcp/*)
- Create tool definition registry
- Build tool invocation pipeline
- Implement context management
```

#### Task 2.3: AG-UI Protocol
```
- Setup SSE event streaming
- Implement AG-UI event types
- Create WebSocket fallback
- Build UI state management
```

#### Task 2.4: ANP Protocol
```
- Implement .well-known endpoints
- Create peer discovery mechanism
- Build DID management (optional for v1)
- Implement peer announcement system
```

### Phase 3: Translation Layer (Priority 3)

#### Task 3.1: Translation Framework
```
- Create ProtocolTranslator interface
- Build TranslationRegistry
- Implement error handling for translations
- Create context preservation system
```

#### Task 3.2: OpenCode Translator
```
- Implement OpenCodeToA2ATranslator
- Create OpenCode client library
- Build session management
- Handle file operations translation
```

#### Task 3.3: Additional Translators
```
- Implement OpenAIToMCPTranslator
- Create ACPToA2ATranslator
- Build generic REST to A2A translator
- Implement error recovery mechanisms
```

### Phase 4: Orchestration (Priority 4)

#### Task 4.1: Workflow Engine
```
- Implement WorkflowDefinition parser
- Create task planning algorithm
- Build parallel task execution
- Implement workflow state management
```

#### Task 4.2: Agent Selection
```
- Create capability matching algorithm
- Implement load balancing
- Build failover mechanism
- Create agent health monitoring
```

### Phase 5: Production Features (Priority 5)

#### Task 5.1: Monitoring & Observability
```
- Setup OpenTelemetry tracing
- Implement metrics collection
- Create health check endpoints
- Build performance monitoring
```

#### Task 5.2: Security Hardening
```
- Implement OAuth 2.0 support
- Create API key management
- Build request validation
- Implement audit logging
```

#### Task 5.3: Documentation & Testing
```
- Generate OpenAPI documentation
- Create integration tests
- Build load testing suite
- Write deployment documentation
```

## 9. Configuration

### 9.1 Environment Variables

```bash
# .env.example
# Server Configuration
PORT=8080
HOST=0.0.0.0
NODE_ENV=development

# Database
DATABASE_URL=postgresql://gateway:password@localhost:5432/agent_gateway
DB_POOL_SIZE=20

# Redis
REDIS_URL=redis://localhost:6379
REDIS_TTL=3600

# Authentication
JWT_SECRET=your-secret-key
JWT_EXPIRATION=24h
API_KEY_HEADER=X-API-Key

# Protocol Settings
A2A_TIMEOUT_MS=30000
MCP_MAX_CONTEXT_SIZE=1048576
AGUI_MAX_CONNECTIONS=1000
ANP_PEER_TIMEOUT_MS=60000

# Rate Limiting
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW_MS=60000

# Logging
LOG_LEVEL=info
LOG_FORMAT=json

# OpenTelemetry
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=agent-gateway
```

### 9.2 Protocol Configuration

```typescript
// src/config/protocols.ts
export const protocolConfig = {
  a2a: {
    version: '1.0',
    maxTaskTimeout: 300000,
    maxMessageSize: 10485760,
    supportedMethods: ['task.execute', 'task.status', 'agent.discover']
  },
  mcp: {
    version: '1.0',
    maxToolTimeout: 60000,
    maxContextSize: 1048576,
    supportedTransports: ['http', 'stdio', 'sse']
  },
  agui: {
    version: '1.0',
    maxConnections: 1000,
    heartbeatInterval: 30000,
    eventTypes: ['state.update', 'user.input', 'agent.response']
  },
  anp: {
    version: '1.0',
    peerTimeout: 60000,
    discoveryInterval: 300000,
    maxPeers: 100
  }
};
```

## 10. Deployment Guide

### 10.1 Local Development

```bash
# Clone and setup
git clone <repository>
cd universal-agent-gateway
npm install

# Setup databases
docker-compose up -d postgres redis

# Run migrations
npm run db:migrate

# Start development server
npm run dev
```

### 10.2 Production Deployment

```bash
# Build production image
docker build -t agent-gateway:latest .

# Deploy with Docker Compose
docker-compose -f docker-compose.prod.yml up -d

# Or deploy to Kubernetes
kubectl apply -f k8s/
```

### 10.3 Agent Registration

```typescript
// Example: Register an OpenCode agent
const response = await fetch('http://gateway:8080/a2a/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-API-Key': 'your-api-key'
  },
  body: JSON.stringify({
    agent_id: 'opencode-frontend',
    name: 'Frontend Development Agent',
    capabilities: ['typescript', 'react', 'ui-development'],
    protocols: ['opencode'],
    endpoint: 'http://opencode-container:4096',
    authentication: {
      type: 'api_key',
      key: 'opencode-key'
    }
  })
});
```

## 11. Testing Strategy

### 11.1 Unit Tests

```typescript
// src/services/__tests__/registry.test.ts
import { describe, it, expect } from 'vitest';
import { RegistryService } from '../registry';

describe('RegistryService', () => {
  it('should register and discover agents by capability', async () => {
    const registry = new RegistryService();
    
    const agent = {
      id: 'test-agent',
      name: 'Test Agent',
      capabilities: ['testing', 'typescript'],
      // ... other fields
    };
    
    await registry.registerAgent(agent);
    
    const discovered = await registry.discoverAgents({
      capabilities: ['typescript']
    });
    
    expect(discovered).toHaveLength(1);
    expect(discovered[0].id).toBe('test-agent');
  });
});
```

### 11.2 Integration Tests

```typescript
// src/__tests__/integration/a2a.test.ts
import { describe, it, expect } from 'vitest';
import app from '../../app';

describe('A2A Protocol Integration', () => {
  it('should handle task execution workflow', async () => {
    const response = await app.request('/a2a/task', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        task_type: 'code_generation',
        content: 'Create a React component',
        required_capabilities: ['react', 'typescript']
      })
    });
    
    expect(response.status).toBe(200);
    const result = await response.json();
    expect(result.task_id).toBeDefined();
  });
});
```

## 12. Monitoring & Observability

### 12.1 Metrics

```typescript
// Key metrics to track
interface GatewayMetrics {
  // Protocol metrics
  requests_total: Counter;
  request_duration_seconds: Histogram;
  active_connections: Gauge;
  
  // Translation metrics
  translations_total: Counter;
  translation_errors_total: Counter;
  translation_duration_seconds: Histogram;
  
  // Agent metrics
  registered_agents: Gauge;
  agent_tasks_total: Counter;
  agent_response_time_seconds: Histogram;
  
  // System metrics
  memory_usage_bytes: Gauge;
  cpu_usage_percent: Gauge;
  database_connections: Gauge;
}
```

### 12.2 Health Checks

```typescript
// src/health/checks.ts
export const healthChecks = {
  database: async () => {
    const result = await db.execute('SELECT 1');
    return result.rows.length > 0;
  },
  
  redis: async () => {
    const pong = await redis.ping();
    return pong === 'PONG';
  },
  
  agents: async () => {
    const agents = await registry.getActiveAgents();
    return agents.length > 0;
  }
};
```

## 13. Security Considerations

### 13.1 Authentication Flow

```
Client → Gateway: API Key or JWT
Gateway → Agent: Agent-specific auth (API key, mTLS, etc.)
Agent → Gateway: Response with agent signature
Gateway → Client: Validated response
```

### 13.2 Security Policies

- Rate limiting per API key
- Request size limits
- Input validation on all endpoints
- SQL injection prevention via parameterized queries
- XSS prevention in AG-UI events
- CORS configuration for web clients
- Network isolation between agent containers

## 14. Roadmap

### Version 1.0 (MVP)
- Core 4 protocols (A2A, MCP, AG-UI, ANP)
- OpenCode translation
- Basic orchestration
- Docker deployment

### Version 1.1
- OpenAI Agent Protocol support
- Advanced workflow orchestration
- Kubernetes deployment
- Prometheus metrics

### Version 2.0
- Multi-region support
- Advanced caching strategies
- GraphQL API option
- Plugin system for custom translators

## Appendix A: Protocol Message Examples

### A2A Task Request
```json
{
  "jsonrpc": "2.0",
  "method": "task.execute",
  "params": {
    "task_type": "code_review",
    "content": "Review this TypeScript file for best practices",
    "required_capabilities": ["typescript", "code_review"],
    "context": {
      "file_path": "/src/app.ts",
      "project_type": "nodejs"
    }
  },
  "id": "task-123"
}
```

### MCP Tool Invocation
```json
{
  "tool": "file_reader",
  "parameters": {
    "path": "/workspaces/project/src/index.ts",
    "encoding": "utf-8"
  },
  "context_id": "ctx-456"
}
```

### AG-UI Event
```json
{
  "type": "agent.thinking",
  "timestamp": 1736880000000,
  "agent_id": "frontend-agent",
  "payload": {
    "message": "Analyzing component structure...",
    "progress": 0.3
  }
}
```

## Appendix B: Error Codes

```typescript
enum ErrorCode {
  // Protocol errors (1xxx)
  INVALID_PROTOCOL = 1001,
  UNSUPPORTED_VERSION = 1002,
  TRANSLATION_FAILED = 1003,
  
  // Agent errors (2xxx)
  AGENT_NOT_FOUND = 2001,
  AGENT_UNAVAILABLE = 2002,
  CAPABILITY_MISMATCH = 2003,
  
  // Task errors (3xxx)
  TASK_TIMEOUT = 3001,
  TASK_FAILED = 3002,
  INVALID_TASK_TYPE = 3003,
  
  // System errors (9xxx)
  INTERNAL_ERROR = 9001,
  DATABASE_ERROR = 9002,
  RATE_LIMIT_EXCEEDED = 9003
}
```