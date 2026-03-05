# Architecture

## System Overview

OpenGate is a three-component platform for remote device management:

| Component | Language | Role |
|-----------|----------|------|
| **Agent** | Rust | Runs on managed devices (Windows/Linux) |
| **Server** | Go | Central hub — QUIC + WebSocket + REST API |
| **Web** | React/TypeScript | Browser-based management UI |

## Component Diagram

```
┌─────────────┐    QUIC/mTLS     ┌──────────────────────────────────┐    HTTP/JSON     ┌──────────────┐
│             │    :9090          │            Server                │    :8080          │              │
│    Agent    │◄─────────────────►│            (Go)                  │◄─────────────────►│     Web      │
│    (Rust)   │                   │                                  │                   │   (React)    │
│             │                   │   ┌───────────┐  ┌────────────┐  │                   │              │
└─────────────┘                   │   │ AgentAPI  │  │  REST API  │  │                   └──────────────┘
                                  │   │  (QUIC)   │  │   (HTTP)   │  │
                                  │   └─────┬─────┘  └──────┬─────┘  │
                                  │         │               │        │
                                  │   ┌─────▼───────────────▼──────┐ │
                                  │   │    SQLite (WAL mode)       │ │
                                  │   └────────────────────────────┘ │
                                  └──────────────────────────────────┘
```

## Connection Model

### Agent → Server (QUIC + mTLS)

```
Agent                                    Server
  │                                        │
  │──── QUIC connect (TLS 1.3, mTLS) ─────►│  Client cert signed by server CA
  │                                        │
  │◄──── ServerHello (binary) ─────────────│  Server opens control stream
  │───── AgentHello (binary) ─────────────►│  Agent responds with identity
  │                                        │
  │◄────── Control messages ──────────────►│  MessagePack-encoded
  │        (register, heartbeat,           │
  │         session requests)              │
  │                                        │
```

On first connection, the server signs an ECDSA P-256 client certificate for the agent from its self-signed CA. All subsequent connections use mutual TLS — the server verifies the agent's certificate on every handshake.

The control stream carries a binary handshake (`ServerHello`/`AgentHello`) followed by MessagePack-encoded control messages for registration, heartbeats, and session negotiation.

### Web → Server (HTTP + JWT)

Standard HTTP with JWT bearer-token authentication. Passwords are bcrypt-hashed and stored in SQLite. The REST API is defined by an OpenAPI 3.0.3 spec (`api/openapi.yaml`) and served by an `oapi-codegen` strict server on a chi v5 router. The same spec generates TypeScript types for the web client via `openapi-typescript` + `openapi-fetch`. See [[API Reference]] for endpoint details.

## Data Flow

```
                    ┌─────────────────────────────────────────────┐
                    │               Server                        │
                    │                                             │
 Agent ──QUIC──►  AgentAPI  ──►  SQLite  ◄──  REST API  ◄──HTTP── Web
                    │               │                             │
                    │           migrations                        │
                    │           (golang-migrate)                  │
                    └─────────────────────────────────────────────┘
```

- **AgentAPI** handles QUIC connections: handshake, registration, heartbeat, disconnect
- **REST API** serves device/group/user management and authentication endpoints
- **SQLite** (WAL mode, single writer) is the shared persistence layer
