# Security baseline

Status: initial requirements; implementation is not yet present.

## Security objectives
Protect user accounts, WhatsApp sessions, messages, tenant data, administrative actions, and infrastructure.

## Threats to design against
- Cross-tenant data access or session takeover.
- Stolen passwords, tokens, pairing codes, or session credentials.
- Malicious or compromised plugins.
- Command abuse, spam, denial of service, and resource exhaustion.
- Insecure APIs, uploads, webhooks, and outbound requests.
- Dependency compromise and supply-chain attacks.
- Sensitive data exposed through logs, backups, crash reports, or Git history.
- Unsafe deployment defaults and excessive privileges.

## Mandatory controls

### Identity and authorization
- Hash passwords using a modern password-hashing algorithm with suitable parameters.
- Use revocable sessions and appropriately short-lived access credentials.
- Enforce authorization on every resource operation.
- Apply least-privilege roles and explicit administrative actions.
- Rate-limit authentication, pairing, and sensitive endpoints.
- Protect state-changing browser requests against CSRF where applicable.

### Tenant isolation
- Scope database reads and writes by verified tenant/user identity.
- Never trust a client-supplied tenant ID without authorization checks.
- Include cross-tenant negative tests.
- Scope jobs, plugin configuration, files, and session operations to the tenant.

### WhatsApp sessions and secrets
- Never commit authentication directories, QR codes, pairing codes, tokens, or session keys.
- Encrypt session material at rest using managed keys or documented envelope encryption.
- Restrict filesystem and database access to the service identity.
- Redact secrets from logs, telemetry, errors, and support bundles.
- Support revocation, logout, and secure deletion workflows.

### Plugins and commands
- Treat third-party plugins as untrusted until reviewed.
- Require explicit capabilities and permissions.
- Validate inputs and bound execution time, memory, concurrency, and output.
- Do not expose unrestricted filesystem, shell, network, or environment access to plugins.
- Audit privileged operations.

### API and infrastructure
- Use TLS for public endpoints.
- Validate request schemas and impose payload limits.
- Apply secure headers, origin controls, and rate limits.
- Keep databases, queues, and session stores off public interfaces.
- Run services as non-root with minimal filesystem and network permissions.
- Pin and audit dependencies; review lockfile changes.
- Encrypt backups and test restoration.

## Privacy
Collect only data needed for each feature. Avoid storing message content unless required and disclosed. Define retention/deletion behavior. Restrict administrative visibility into private conversations. Provide controls to disconnect accounts and delete user data.

## Responsible automation
Do not provide features intended for unsolicited bulk messaging, harassment, impersonation, or bypassing platform safeguards. Enforce opt-in, rate limits, and safe defaults.

## Security reporting
Do not publish exploit details or credentials in public issues. Use GitHub private vulnerability reporting if enabled; configure a dedicated security contact before public release.

## Release gate
Do not call a release production-ready until authentication, authorization, tenant isolation, session storage, plugin boundaries, rate limiting, logging redaction, dependency review, backup/restore, and security tests have been reviewed.