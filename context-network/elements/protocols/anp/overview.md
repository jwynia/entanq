# ANP Protocol (Agent Network Protocol)

## Purpose
The Agent Network Protocol (ANP) enables decentralized agent discovery and peer-to-peer communication using open standards like .well-known and DIDs (Decentralized Identifiers).

## Classification
- **Domain:** Protocol Specification
- **Stability:** Semi-stable
- **Abstraction:** Detailed
- **Confidence:** Evolving

## Overview

ANP (Agent Network Protocol) is a decentralized discovery protocol inspired by web standards. It provides:

- **Decentralized Discovery**: Find agents without a central registry
- **.well-known Support**: Standard discovery via `/.well-known/agent.jsonld`
- **DID Integration**: Decentralized identifiers for agent identity (v1 basic support)
- **Peer Announcement**: Agents can announce themselves to peers
- **Network Topology**: Build mesh networks of agents

## Key Concepts

### Agent Metadata (JSON-LD)

ANP uses JSON-LD for semantic agent description:

```json
{
  "@context": "https://schema.org/",
  "@type": "SoftwareAgent",
  "@id": "did:web:example.com:agents:frontend",
  "name": "Frontend Development Agent",
  "description": "Specializes in React and TypeScript development",
  "capabilities": [
    {"@type": "Skill", "name": "typescript"},
    {"@type": "Skill", "name": "react"},
    {"@type": "Skill", "name": "ui-development"}
  ],
  "protocols": ["a2a", "mcp", "opencode"],
  "endpoint": "https://example.com/agents/frontend",
  "publicKey": {
    "@type": "CryptographicKey",
    "id": "did:web:example.com:agents:frontend#key-1",
    "publicKeyPem": "-----BEGIN PUBLIC KEY-----\n..."
  }
}
```

### Decentralized Identifier (DID)

DIDs provide globally unique, verifiable agent identities:

```
did:web:gateway.example.com:agents:frontend-agent
```

**DID Methods Supported (v1.0):**
- `did:web`: Web-based DIDs (primary)
- `did:key`: Cryptographic key-based DIDs (basic)

### Peer Information

Peers represent other agents in the network:

```json
{
  "did": "did:web:peer.example.com:agents:backend",
  "endpoint": "https://peer.example.com/agents/backend",
  "capabilities": ["database", "api-development"],
  "last_seen": "2025-10-14T10:30:00Z",
  "trust_score": 0.85,
  "public_key": "..."
}
```

### Peer Announcement

Agents announce themselves to discovered peers:

```json
{
  "did": "did:web:example.com:agents:frontend",
  "endpoint": "https://example.com/agents/frontend",
  "capabilities": ["typescript", "react"],
  "protocol_version": "1.0",
  "announcement_id": "announce-12345",
  "timestamp": "2025-10-14T10:00:00Z",
  "signature": "..."
}
```

## Endpoints

### Discovery

#### `GET /.well-known/agent.jsonld`
Retrieve agent metadata in JSON-LD format.

**Response:** ANPAgentMetadata (JSON-LD)

**Example:**
```bash
curl https://gateway.example.com/.well-known/agent.jsonld
```

#### `GET /.well-known/agent.json`
Retrieve agent metadata in plain JSON (A2A compatible).

**Response:** AgentCard

### DID Management

#### `POST /anp/did/create`
Create a new DID for an agent.

**Request Body:**
```json
{
  "method": "web",
  "identifier": "agents/new-agent"
}
```

**Response:**
```json
{
  "did": "did:web:gateway.example.com:agents:new-agent",
  "keys": {
    "public": "-----BEGIN PUBLIC KEY-----\n...",
    "private": "-----BEGIN PRIVATE KEY-----\n..."
  },
  "document_url": "https://gateway.example.com/.well-known/did.json"
}
```

#### `POST /anp/did/resolve`
Resolve a DID to its DID Document.

**Request Body:**
```json
{
  "did": "did:web:peer.example.com:agents:backend"
}
```

**Response:** DID Document

### Peer Management

#### `POST /anp/peer/announce`
Announce this agent to the network.

**Request Body:** PeerAnnouncement

**Response:**
```json
{
  "announced_to": 5,
  "announcement_id": "announce-12345",
  "timestamp": "2025-10-14T10:00:00Z"
}
```

#### `GET /anp/peers`
List known peers in the network.

**Query Parameters:**
- `capabilities`: Filter by capability (optional)
- `since`: Return peers seen since timestamp (optional)

**Response:**
```json
{
  "peers": [
    {
      "did": "...",
      "endpoint": "...",
      "capabilities": [...],
      "last_seen": "..."
    }
  ],
  "total": 12
}
```

#### `POST /anp/peer/verify`
Verify a peer's signature and trust status.

**Request Body:**
```json
{
  "did": "did:web:peer.example.com:agents:backend",
  "message": "original message",
  "signature": "signature to verify"
}
```

**Response:**
```json
{
  "verified": true,
  "trust_score": 0.85,
  "verified_at": "2025-10-14T10:30:00Z"
}
```

## Protocol Flow

### Decentralized Discovery Flow

```mermaid
sequenceDiagram
    participant AgentA
    participant Gateway
    participant AgentB

    Note over AgentA,AgentB: Bootstrap discovery

    AgentA->>Gateway: GET /.well-known/agent.jsonld
    Gateway-->>AgentA: Agent metadata with known peers

    AgentA->>AgentA: Parse peer list from metadata

    loop For each peer
        AgentA->>AgentB: GET /.well-known/agent.jsonld
        AgentB-->>AgentA: Peer metadata
        AgentA->>AgentA: Verify signature & trust
        AgentA->>AgentA: Add to peer list
    end

    Note over AgentA: AgentA now knows network topology
```

### Peer Announcement Flow

```mermaid
sequenceDiagram
    participant NewAgent
    participant Gateway
    participant ExistingPeers

    NewAgent->>Gateway: POST /anp/peer/announce
    Gateway->>Gateway: Verify agent signature
    Gateway->>Gateway: Add to peer list

    loop For each known peer
        Gateway->>ExistingPeers: Forward announcement
        ExistingPeers->>ExistingPeers: Verify & add peer
    end

    Gateway-->>NewAgent: Announcement confirmed
```

## Trust and Security

### Web of Trust

ANP builds a decentralized web of trust:

1. **Direct Trust**: Agents you've interacted with successfully
2. **Transitive Trust**: Peers recommended by trusted agents
3. **Reputation**: Accumulated trust scores from interactions

### Signature Verification

All peer announcements must be signed:

```javascript
// Pseudo-code
const announcement = {
  did: 'did:web:example.com:agents:frontend',
  endpoint: '...',
  timestamp: '...'
};

const signature = signWithPrivateKey(
  JSON.stringify(announcement),
  privateKey
);

// Receivers verify:
verifySignature(announcement, signature, publicKey);
```

### Trust Scoring

Trust scores range from 0.0 to 1.0:

- **1.0**: Fully trusted (verified identity, successful interactions)
- **0.7-0.9**: Generally trusted (some positive interactions)
- **0.4-0.6**: Neutral (new peer, unverified)
- **0.1-0.3**: Low trust (failed interactions, suspicious behavior)
- **0.0**: Blocked/blacklisted

## Discovery Strategies

### Bootstrap Discovery

1. Start with a known gateway or seed peer
2. Fetch `.well-known/agent.jsonld`
3. Parse peer list from metadata
4. Recursively discover peers of peers

### Multicast Discovery (Local Networks)

For local agent discovery:

```
mDNS: _agent._tcp.local
TXT: did=did:web:... endpoint=http://...
```

### DHT-based Discovery (Future)

Planned for v2.0: Distributed Hash Table for agent discovery.

## Version 1.0 Limitations

ANP v1.0 provides **basic** decentralized discovery:

- ✓ .well-known agent metadata
- ✓ Basic DID support (did:web, did:key)
- ✓ Peer announcement and listing
- ✗ Full DID resolution (only web and key methods)
- ✗ Advanced trust algorithms
- ✗ DHT-based discovery
- ✗ Peer-to-peer encrypted communication

Full decentralized operation is planned for v2.0.

## Authentication

ANP endpoints are **optionally authenticated**:

- Public endpoints (`.well-known/*`): No auth required
- Peer management (`/anp/peer/*`): Auth recommended
- DID creation (`/anp/did/create`): Auth required

## Implementation Notes

- DID resolution for `did:web` is done via HTTPS GET
- DID resolution for `did:key` is done locally (cryptographic derivation)
- Peer lists are cached with TTL (default 5 minutes)
- Trust scores decay over time without interaction
- Agents should re-announce periodically (recommended: hourly)
- Signature verification is **mandatory** for peer trust

## Interoperability

ANP is designed to interoperate with:

- **W3C DIDs**: Follows W3C DID Core specification
- **JSON-LD**: Uses Schema.org vocabulary
- **Verifiable Credentials**: Can integrate with VC ecosystem (v2.0)
- **ActivityPub**: Compatible discovery patterns (future)

## Related Documentation

- [ANP Discovery Patterns](discovery.md)
- [DID Management Guide](dids.md)
- [Trust and Security Model](trust.md)
- [Peer-to-Peer Communication](p2p.md)

## Relationships
- **Parent Nodes:** [protocols/index.md](../index.md)
- **Child Nodes:**
  - discovery.md (discovery patterns)
  - dids.md (DID management)
  - trust.md (trust model)
  - p2p.md (peer communication)
- **Related Nodes:**
  - [core-services/registry/](../../core-services/registry/) - stores peer information
  - [decisions/did-method-selection.md](../../decisions/) - DID method choice rationale

## Metadata
- **Created:** 2025-10-14
- **Last Updated:** 2025-10-14
- **Updated By:** Claude Code (AI Agent)

## Change History
- 2025-10-14: Created ANP protocol overview from design document
