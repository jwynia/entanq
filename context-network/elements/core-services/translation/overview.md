# Translation Engine

## Purpose
Converts messages between native agent protocols (OpenCode, OpenAI, etc.) and standard protocols (A2A, MCP, AG-UI, ANP).

## Classification
- **Domain:** Core Service
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

The Translation Engine is the protocol adapter layer that enables heterogeneous agents to communicate. It provides:

- Stateless protocol translation
- Context preservation across translations
- Error code mapping
- Extensible translator registry
- Protocol versioning support

## Key Principles

1. **Protocol Agnosticism**: No preferential treatment of any protocol
2. **Stateless Translation**: Translators are pure functions
3. **Context Preservation**: Minimize information loss
4. **Extensibility**: New translators added via registry pattern

## Architecture

```typescript
interface ProtocolTranslator<TSource, TTarget> {
  canTranslate(source: ProtocolType, target: ProtocolType): boolean;
  translate(message: TSource): Promise<TTarget>;
  preserveContext(context: Record<string, unknown>): Record<string, unknown>;
  handleError(error: Error): TranslationError;
}

class TranslationRegistry {
  private translators = new Map<string, ProtocolTranslator<any, any>>();

  register(source: ProtocolType, target: ProtocolType, translator: ProtocolTranslator<any, any>): void;
  async translate(source: ProtocolType, target: ProtocolType, message: unknown): Promise<unknown>;
}
```

## Example Translator: OpenCode ↔ A2A

```typescript
class OpenCodeToA2ATranslator implements ProtocolTranslator<OpenCodeMessage, A2AMessage> {
  async translate(openCodeMsg: OpenCodeMessage): Promise<A2AMessage> {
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
        },
        timeout_ms: openCodeMsg.timeout || 30000
      },
      id: openCodeMsg.message_id
    };
  }

  preserveContext(context: Record<string, unknown>): Record<string, unknown> {
    // Preserve OpenCode-specific context
    return {
      ...context,
      protocol_metadata: {
        session_type: context.session_type,
        workspace: context.workspace
      }
    };
  }
}
```

## Translation Pairs

v1.0 supports these translation pairs:

| Source | Target | Translator | Phase |
|--------|--------|-----------|-------|
| OpenCode | A2A | OpenCodeToA2ATranslator | Phase 3 |
| A2A | OpenCode | A2AToOpenCodeTranslator | Phase 3 |
| OpenAI | MCP | OpenAIToMCPTranslator | Phase 3 |
| MCP | OpenAI | MCPToOpenAITranslator | Phase 3 |
| IBM ACP | A2A | ACPToA2ATranslator | Phase 3 |
| A2A | IBM ACP | A2AToACPTranslator | Phase 3 |

## Context Preservation Strategy

Context preservation rules:

1. **Lossless**: Core fields map directly (e.g., task content)
2. **Metadata**: Protocol-specific data goes into `context.original_protocol`
3. **Namespacing**: Avoid name collisions with prefixes
4. **Documentation**: Document unavoidable information loss

## Error Translation

Errors are mapped between protocol formats:

```typescript
class ErrorTranslator {
  translate(error: NativeError, targetProtocol: ProtocolType): StandardError {
    const errorCode = this.mapErrorCode(error.code, targetProtocol);
    const message = this.translateMessage(error.message, targetProtocol);

    return {
      code: errorCode,
      message,
      original_error: {
        protocol: error.protocol,
        code: error.code,
        details: error.details
      }
    };
  }
}
```

## Performance Targets

- **Translation Overhead**: <100ms (target), <50ms (ideal)
- **Throughput**: 1000+ translations/second
- **Memory**: <1MB per active translation
- **Concurrency**: Handle 100+ concurrent translations

## Implementation Phase

**Phase 3: Translation Layer**

Tasks:
1. Implement ProtocolTranslator interface
2. Create TranslationRegistry
3. Implement OpenCodeToA2ATranslator (bidirectional)
4. Implement OpenAIToMCPTranslator (bidirectional)
5. Implement ACPToA2ATranslator (bidirectional)
6. Add error translation
7. Write comprehensive unit tests
8. Integration tests with real agents

## Related Documentation

- [OpenCode Translation](../../integrations/opencode/translation.md)
- [OpenAI Translation](../../integrations/openai/translation.md)
- [IBM ACP Translation](../../integrations/acp/translation.md)

## Relationships
- **Parent Nodes:** [core-services/index.md](../index.md)
- **Dependencies:**
  - [core-services/registry/](../registry/) - for agent protocol lookup
- **Used By:**
  - [core-services/orchestration/](../orchestration/) - for agent communication
  - [protocols/a2a/](../../protocols/a2a/) - for task translation
  - [protocols/mcp/](../../protocols/mcp/) - for tool translation

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created Translation Engine overview
