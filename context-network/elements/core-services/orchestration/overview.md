# Orchestration Engine

## Purpose
Coordinates multi-agent workflows, selects appropriate agents based on capabilities, and manages task lifecycle.

## Classification
- **Domain:** Core Service
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

The Orchestration Engine manages complex, multi-agent workflows. It provides:

- Workflow planning and task decomposition
- Agent selection based on capabilities and load
- Task lifecycle management (pending → running → completed/failed)
- Context management across multi-step workflows
- Failover and retry logic

## Key Responsibilities

1. **Workflow Planning**: Break complex tasks into sub-tasks with dependencies
2. **Agent Selection**: Choose best agent(s) for each task based on capabilities, availability, load
3. **Task Execution**: Manage task state transitions and error handling
4. **Context Management**: Maintain workflow state across multiple agent interactions
5. **Coordination**: Parallelize independent tasks, serialize dependent tasks

## Core Methods

```typescript
class OrchestrationService {
  constructor(
    private registry: RegistryService,
    private translation: TranslationService
  ) {}

  async executeWorkflow(workflow: WorkflowDefinition): Promise<WorkflowResult>;
  async executeTask(agent: Agent, task: Task): Promise<TaskResult>;
  async selectAgent(criteria: AgentSelectionCriteria): Promise<Agent>;
  async planTasks(workflow: WorkflowDefinition): Task[];
  private async updateWorkflowContext(workflow: WorkflowDefinition, result: TaskResult): Promise<void>;
}
```

## Workflow Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant Orchestration
    participant Registry
    participant Translation
    participant AgentA
    participant AgentB

    Client->>Orchestration: executeWorkflow(workflow)
    Orchestration->>Orchestration: planTasks(workflow)

    loop For each task
        Orchestration->>Registry: discoverAgents(capabilities)
        Registry-->>Orchestration: matching agents
        Orchestration->>Orchestration: selectAgent (best match)
        Orchestration->>Translation: translate(task, agent.protocol)
        Translation-->>Orchestration: translated task
        Orchestration->>AgentA: execute task
        AgentA-->>Orchestration: result
        Orchestration->>Translation: translate(result, standard)
        Orchestration->>Orchestration: updateWorkflowContext(result)
    end

    Orchestration-->>Client: WorkflowResult
```

## Agent Selection Strategy

```typescript
async selectAgent(criteria: AgentSelectionCriteria): Promise<Agent> {
  const candidates = await this.registry.discoverAgents({
    capabilities: criteria.required_capabilities
  });

  if (candidates.length === 0) {
    throw new Error('No suitable agent found');
  }

  // Scoring factors
  return candidates
    .map(agent => ({
      agent,
      score: this.scoreAgent(agent, criteria)
    }))
    .sort((a, b) => b.score - a.score)[0].agent;
}

private scoreAgent(agent: Agent, criteria: AgentSelectionCriteria): number {
  let score = 0;

  // +1 for each matching capability beyond required
  score += agent.capabilities.filter(c =>
    criteria.preferred_capabilities?.includes(c)
  ).length;

  // +2 if recently active (< 5 min)
  const lastSeenDelta = Date.now() - agent.last_seen_at.getTime();
  if (lastSeenDelta < 300000) score += 2;

  // -1 if currently loaded (future: track active tasks)
  // if (agent.active_tasks > 5) score -= 1;

  return score;
}
```

## Task State Machine

```
pending → running → completed
                 ↘ failed → retry (up to 3 times)
                         ↘ permanently_failed
```

## Workflow Context Management

Context flows through the workflow:

```typescript
interface WorkflowContext {
  workflow_id: string;
  state: Record<string, unknown>; // Accumulated results
  variables: Record<string, unknown>; // User-defined variables
  task_results: TaskResult[]; // History of completed tasks
}

private async updateWorkflowContext(
  workflow: WorkflowDefinition,
  result: TaskResult
): Promise<void> {
  workflow.context.task_results.push(result);

  // Extract outputs for next tasks
  if (result.output && typeof result.output === 'object') {
    Object.assign(workflow.context.state, result.output);
  }
}
```

## Error Handling and Retries

```typescript
private async executeTaskWithRetry(
  agent: Agent,
  task: Task,
  maxRetries: number = 3
): Promise<TaskResult> {
  let attempt = 0;
  let lastError: Error | null = null;

  while (attempt < maxRetries) {
    try {
      return await this.executeTask(agent, task);
    } catch (error) {
      lastError = error as Error;
      attempt++;

      if (attempt < maxRetries) {
        const backoffMs = Math.pow(2, attempt) * 1000; // Exponential backoff
        await new Promise(resolve => setTimeout(resolve, backoffMs));
      }
    }
  }

  throw new Error(`Task failed after ${maxRetries} attempts: ${lastError?.message}`);
}
```

## Performance Targets

- **Workflow Planning**: <100ms for typical workflows (<10 tasks)
- **Agent Selection**: <50ms (leverages Registry caching)
- **Task Execution Overhead**: <200ms (orchestration + translation)
- **Parallel Tasks**: Up to 10 concurrent tasks per workflow

## Implementation Phase

**Phase 4: Orchestration**

Tasks:
1. Implement WorkflowDefinition and Task models
2. Create task planning algorithm
3. Implement agent selection with scoring
4. Build task execution with lifecycle management
5. Add context management
6. Implement retry and failover logic
7. Add workflow state persistence
8. Write unit and integration tests

## Related Documentation

- [Workflow Examples](workflows.md)
- [Agent Selection Algorithm](agent-selection.md)
- [A2A Task Execution](../../protocols/a2a/overview.md)

## Relationships
- **Parent Nodes:** [core-services/index.md](../index.md)
- **Dependencies:**
  - [core-services/registry/](../registry/) - agent discovery
  - [core-services/translation/](../translation/) - protocol conversion
- **Used By:**
  - [protocols/a2a/](../../protocols/a2a/) - task delegation endpoints

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created Orchestration Engine overview
