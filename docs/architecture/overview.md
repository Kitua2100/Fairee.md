# Fairee.md — Architecture overview

Status: initial design baseline. Last updated: 2026-12-12.

## Goals
Support individual users and multi-user operators without treating a shared server as a shared trust boundary. Isolate users, WhatsApp sessions, credentials, commands, and operational data.

## Architectural style
Start with a modular monolith: one deployable application, explicit internal module contracts, and separate transport, domain, persistence, and interface layers. Split workers into separate processes only when operational evidence justifies it. External APIs must never bypass domain authorization.

## Logical components
| Component | Responsibility |
|---|---|
| API / Control plane | Authentication, management operations, health endpoints |
| Identity and access | Users, roles, permissions, tenant membership |
| Tenant boundary | Resolves acting tenant and enforces ownership |
| Connection manager | Starts, stops, supervises, and limits connections |
| Session vault | Securely stores session material scoped to its owner |
| Transport adapters | Encapsulate provider/protocol-specific behavior |
| Messaging domain | Normalizes inbound events and outbound requests |
| Command registry | Discovers commands and applies permissions and limits |
| Plugin runtime | Loads approved extensions with explicit capabilities |
| Persistence | Durable users, settings, session metadata, audit records |
| Job processing | Retries and long-running work outside message handling |
| Observability | Structured logs, metrics, health, and audit events |

## Multi-user isolation
Every user-owned resource has an explicit owner or tenant identifier. Authorization is enforced in service/domain logic, not only in UI routes.

1. A user cannot read, modify, stop, or delete another user's connection.
2. Commands execute with the identity and permissions of their owning tenant.
3. Plugin configuration and secrets are tenant-scoped.
4. Background jobs carry verified tenant context.
5. Administrative access is explicit, limited, and auditable.
6. Tests cover cross-tenant access attempts for every resource type.

Never rely on hidden global mutable state to identify the current user.

## WhatsApp transport boundary
The core application must not depend directly on provider-specific socket or message objects. An adapter translates provider events into internal domain events and authorized send requests into provider operations.

The adapter contract should cover connect/disconnect/reconnect, connection state, pairing lifecycle where supported, inbound normalization, outbound text/media, group events where supported, logout, credential cleanup, backoff, and provider errors.

Provider-specific code stays inside its adapter. Evaluate official supported integration options and applicable terms before selecting a production transport. Any unofficial protocol adapter must be isolated, documented as higher risk, and never represented as an official integration.

## Command and plugin lifecycle
A plugin declares a stable identifier and version, description, configuration schema, required capabilities, permissions, supported events, input validation, resource limits, timeout behavior, and audit requirements.

Plugins are disabled by default until explicitly enabled by an authorized administrator. A plugin must not receive unrestricted access to sessions, files, environment variables, or tenant data.

## Reliability
- Bounded retries with exponential backoff and jitter.
- No infinite reconnect loops.
- Idempotent background jobs where possible.
- Per-user and per-connection concurrency limits.
- Separate health/readiness and liveness checks.
- Graceful shutdown and recoverable state.
- Never log pairing codes, tokens, session credentials, or message contents by default.

## Initial deployment shape
Reverse proxy with TLS; application API/control process; isolated connection worker; durable database; optional queue/cache when justified; private encrypted session storage; backups and restore verification; centralized redacted logs.

Production services run as non-root identities with minimal filesystem permissions, restricted network exposure, and documented resource limits.

## Architecture decision records
Record significant choices in docs/decisions/ with context, options, decision, consequences, and date. Required decisions include runtime/package management, WhatsApp transport/compliance, database/tenant isolation, session encryption/key management, API framework/authentication, plugin trust/execution, and deployment/process supervision.

## Delivery sequence
1. Repository standards, threat model, and architecture decisions.
2. TypeScript application skeleton and quality checks.
3. Identity, authorization, and tenant isolation.
4. Session lifecycle abstractions and transport adapter contract.
5. Controlled transport integration with lifecycle tests.
6. Messaging domain, command registry, and safe plugin capabilities.
7. Management API and dashboard.
8. Deployment hardening, monitoring, backup/restore, and release validation.

Each stage requires tests and a documented acceptance checklist.