# Authentication Service

## Purpose
Verifies client and agent identities, manages sessions, enforces rate limits, and audits security events.

## Classification
- **Domain:** Core Service
- **Stability:** Stable
- **Abstraction:** Detailed
- **Confidence:** Established

## Overview

The Authentication Service handles all identity verification and access control. It provides:

- JWT token generation and validation
- API key management
- Agent identity verification
- Rate limiting per API key
- Security audit logging

## Authentication Methods

### JWT (JSON Web Tokens)

Stateless authentication for user sessions:

```typescript
interface JWTPayload {
  sub: string; // User ID
  role: 'user' | 'agent' | 'admin';
  capabilities?: string[]; // For agents
  iat: number; // Issued at
  exp: number; // Expiration
}

// Token creation
const token = await jose.sign(payload, secretKey, {
  algorithm: 'HS256',
  expiresIn: '24h'
});

// Token validation
const { payload } = await jose.verify(token, secretKey);
```

### API Keys

Long-lived credentials for programmatic access:

```typescript
interface APIKey {
  key_id: string;
  key_hash: string; // bcrypt hash of actual key
  user_id: string;
  name: string; // "Production Server"
  scopes: string[]; // ['agents:read', 'agents:write']
  rate_limit: number; // requests per minute
  created_at: Date;
  expires_at?: Date;
}
```

## Core Methods

```typescript
class AuthenticationService {
  // JWT management
  async createToken(userId: string, role: string): Promise<string>;
  async validateToken(token: string): Promise<JWTPayload>;
  async refreshToken(oldToken: string): Promise<string>;

  // API key management
  async createAPIKey(userId: string, options: APIKeyOptions): Promise<{ keyId: string; key: string }>;
  async validateAPIKey(key: string): Promise<APIKey>;
  async revokeAPIKey(keyId: string): Promise<void>;

  // Rate limiting
  async checkRateLimit(keyId: string): Promise<boolean>;
  async recordRequest(keyId: string): Promise<void>;

  // Agent identity
  async verifyAgentIdentity(agentId: string, credentials: Credentials): Promise<boolean>;

  // Audit logging
  private async logSecurityEvent(event: SecurityEvent): Promise<void>;
}
```

## Middleware Integration

```typescript
// Hono middleware for JWT authentication
app.use('/api/*', async (c, next) => {
  const token = c.req.header('Authorization')?.replace('Bearer ', '');

  if (!token) {
    return c.json({ error: 'Authentication required' }, 401);
  }

  try {
    const payload = await authService.validateToken(token);
    c.set('user', payload);
    await next();
  } catch (error) {
    return c.json({ error: 'Invalid token' }, 401);
  }
});

// API key authentication
app.use('/api/*', async (c, next) => {
  const apiKey = c.req.header('X-API-Key');

  if (apiKey) {
    try {
      const keyData = await authService.validateAPIKey(apiKey);
      const allowed = await authService.checkRateLimit(keyData.key_id);

      if (!allowed) {
        return c.json({ error: 'Rate limit exceeded' }, 429);
      }

      c.set('apiKey', keyData);
      await next();
      await authService.recordRequest(keyData.key_id);
    } catch (error) {
      return c.json({ error: 'Invalid API key' }, 401);
    }
  } else {
    await next(); // Try JWT auth
  }
});
```

## Rate Limiting

Implemented using Redis with sliding window algorithm:

```typescript
async checkRateLimit(keyId: string): Promise<boolean> {
  const key = `rate_limit:${keyId}`;
  const now = Date.now();
  const windowMs = 60000; // 1 minute window

  // Remove old entries
  await this.redis.zremrangebyscore(key, 0, now - windowMs);

  // Count requests in window
  const count = await this.redis.zcard(key);
  const limit = await this.getKeyRateLimit(keyId);

  if (count >= limit) {
    return false; // Rate limit exceeded
  }

  return true;
}

async recordRequest(keyId: string): Promise<void> {
  const key = `rate_limit:${keyId}`;
  const now = Date.now();

  await this.redis.zadd(key, now, `${now}-${Math.random()}`);
  await this.redis.expire(key, 60); // Cleanup after 1 minute
}
```

## Security Audit Logging

All security-relevant events are logged:

```typescript
interface SecurityEvent {
  type: 'login' | 'logout' | 'auth_failure' | 'key_created' | 'key_revoked' | 'rate_limit_exceeded';
  user_id?: string;
  key_id?: string;
  ip_address: string;
  user_agent: string;
  success: boolean;
  details?: Record<string, unknown>;
  timestamp: Date;
}

private async logSecurityEvent(event: SecurityEvent): Promise<void> {
  await this.db.insert('security_audit_log', event);

  if (event.type === 'auth_failure') {
    // Alert on repeated failures
    const recentFailures = await this.getRecentFailures(event.ip_address);
    if (recentFailures > 5) {
      await this.alertSecurityTeam(event);
    }
  }
}
```

## Agent Authentication

Agents authenticate using credentials in their AgentCard:

```typescript
async verifyAgentIdentity(
  agentId: string,
  credentials: Credentials
): Promise<boolean> {
  const agent = await this.registry.getAgent(agentId);

  if (!agent) return false;

  switch (agent.authentication.type) {
    case 'api_key':
      return credentials.api_key === agent.authentication.key;

    case 'oauth2':
      return await this.verifyOAuthToken(credentials.token, agent.authentication.config);

    case 'mtls':
      return await this.verifyCertificate(credentials.certificate, agent.authentication.ca_cert);

    default:
      return false;
  }
}
```

## Performance Targets

- **Token Validation**: <5ms (JWT verification)
- **API Key Validation**: <10ms (DB lookup + hash verification)
- **Rate Limit Check**: <2ms (Redis operation)
- **Throughput**: 10,000+ auth checks per second

## Security Best Practices

- JWT secrets stored in environment variables, never in code
- API keys hashed with bcrypt before storage
- Rate limiting enforced at multiple levels
- Failed authentication attempts logged and monitored
- Token expiration enforced (default 24h)
- API keys can have expiration dates
- Security audit log retained for 90 days

## Implementation Phase

**Phase 1: Core Infrastructure**

Tasks:
1. Implement JWT creation and validation (using jose library)
2. Create API key generation and validation
3. Build rate limiting with Redis
4. Implement Hono middleware
5. Add security audit logging
6. Write comprehensive security tests
7. Document security model

## Related Documentation

- [Security Model](../../foundation/principles.md#safety-and-security-standards)
- [API Authentication](../../technical/api-specs/authentication.md)

## Relationships
- **Parent Nodes:** [core-services/index.md](../index.md)
- **Dependencies:**
  - [infrastructure/database/](../../infrastructure/database/) - store API keys and audit log
  - [infrastructure/redis/](../../infrastructure/redis/) - rate limiting
- **Used By:**
  - All protocol endpoints - authentication middleware
  - [core-services/registry/](../registry/) - agent verification

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created Authentication Service overview
