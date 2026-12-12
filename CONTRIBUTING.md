# Contributing to Fairee.md

Thank you for helping build Fairee.md. The project prioritizes security, maintainability, and clear ownership boundaries.

## Before changing code
1. Read the README, architecture overview, and security baseline.
2. Check open issues and existing architecture decisions.
3. Keep changes focused and explain the problem they solve.
4. Do not copy code, branding, or distinctive assets from other projects without a compatible license and attribution.

## Engineering expectations
- Use TypeScript with strict compiler settings once the application skeleton is established.
- Prefer small modules with explicit interfaces and dependencies.
- Validate untrusted input at system boundaries.
- Enforce authorization in the domain/service layer.
- Add tests for normal behavior, failure paths, and unauthorized access.
- Avoid hidden global state and unbounded background work.
- Document configuration and operational consequences.
- Keep dependencies purposeful and review security implications.

## Secrets and data
Never commit environment files, credentials, API keys, WhatsApp session data, pairing codes, private keys, production databases, user exports, or personal message content.

Use an example environment file containing placeholders only. Rotate any credential that is accidentally exposed; deleting it from the latest commit is insufficient if it remains in Git history.

## Changes and review
- Use descriptive branch names such as feature/session-lifecycle or fix/tenant-authorization.
- Use clear, imperative commit messages.
- Keep pull requests focused and include tests and documentation.
- Do not merge failing checks.
- Treat security-sensitive changes as requiring explicit review.

## Definition of done
A change is complete only when behavior matches the requirement; inputs and permissions are validated; relevant tests pass; failure and cleanup paths are handled; logs do not expose secrets or unnecessary personal data; documentation is updated; and unrelated artifacts are excluded.

## Responsible use
Contributions must not enable spam, harassment, account compromise, unauthorized surveillance, or evasion of platform safeguards.