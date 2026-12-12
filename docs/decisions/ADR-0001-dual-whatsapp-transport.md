# ADR-0001: Support two WhatsApp transport adapters

- Status: Accepted
- Date: 2026-12-12
- Decision owners: Fairee.md project

## Context
Fairee.md must support both individual and multi-user use cases across self-hosted and cloud deployments. One WhatsApp integration method does not provide the same onboarding, capabilities, operational constraints, or compliance posture for every use case.

## Decision
Design a provider-neutral transport interface and plan two separately implemented adapters:

1. **WhatsApp Cloud API adapter** — official Meta business platform integration, using supported authentication, webhooks, and API operations.
2. **Baileys adapter** — separate WhatsApp Web protocol integration for QR/pairing workflows, explicitly treated as unofficial and subject to compatibility, platform-policy, and account-risk review.

The core messaging domain must not import Baileys or Cloud API SDK types. Both adapters map into shared internal message, connection-state, and error contracts.

## Consequences
- Shared command and business logic can work across supported transports.
- Each adapter has independent configuration, lifecycle, tests, health reporting, and documentation.
- Features differ by provider; the platform must expose capability discovery rather than promise identical behavior.
- Cloud API onboarding, account eligibility, templates, and messaging policies remain distinct from WhatsApp Web pairing.
- Baileys must be isolated behind an explicit risk boundary and reviewed against current WhatsApp terms and applicable law.
- No adapter may bypass user consent, authorization, rate limits, or abuse safeguards.

## Acceptance requirements
- Contract tests run against both adapter implementations.
- Tenant isolation is tested for connection ownership and all send/receive operations.
- Provider credentials and session material are never shared across tenants or adapters.
- Disconnect, revocation, retries, and failure states are tested.
- Documentation clearly identifies official versus unofficial integration status.