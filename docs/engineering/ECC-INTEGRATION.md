# ECC integration plan

**Foundation:** Everything Claude Code (ECC), official source: https://github.com/affaan-m/ECC  
**Execution harness:** OpenAI Codex  
**Status:** Source inspected on 2026-12-12; local Codex installation and runtime verification remain pending.

## Purpose

Use ECC as a shared engineering toolkit across Fairee.md, Vectra-XMD, and Jamrose. ECC provides reusable workflows and engineering practices; it is not a runtime dependency and does not combine the products.

## Shared versus project-specific

Shared Codex environment:
- Install the native ECC Codex plugin once in the active Codex environment, after checking the local Codex version and existing plugin registrations.
- Curate useful skills for planning, architecture, code review, testing, security, debugging, and documentation.
- Review the plugin's MCP configuration, hooks, scripts, runtime dependencies, and permissions before enabling optional capabilities.
- Require explicit approval for privileged actions, merges, releases, and deployments.

Each repository:
- Keep its own AGENTS.md with product-specific instructions.
- Keep architecture decisions, dependencies, tests, secrets, and release lifecycle separate.
- Add project-specific skills only when a repeatable workflow is genuinely unique to that project.
- Do not copy ECC wholesale into each repository or install overlapping integration methods.

## Verified ECC Codex installation path

The official ECC repository currently documents a native Codex plugin path. Its Codex plugin guide specifies Codex 0.146.0 or newer and these commands:

```bash
codex plugin marketplace add affaan-m/ECC
codex plugin add ecc@ecc
codex plugin list --json
```

After installation, restart Codex. Use `/plugins` to inspect plugin registration and `/hooks` to review hook definitions. Plugin enablement and hook trust are separate controls: do not trust or enable hooks until their behavior has been reviewed. The official guide says to invoke `$configure-ecc` inside Codex for guided configuration.

The plugin currently declares a Chrome DevTools MCP server. Treat it as an optional capability requiring review; do not assume GitHub access or other MCP integrations are supplied by ECC. Existing connected GitHub access remains a separate integration.

Do not combine the native plugin path with the deprecated `bash scripts/sync-ecc-to-codex.sh` managed-sync path. They are separate mechanisms and can create confusing duplicate configuration.

## Safe adoption sequence

1. Inspect the official source, Codex plugin manifest, marketplace entry, skills, MCP configuration, hooks, scripts, and dependencies.
2. Check the local Codex version and existing plugin list. Confirm the active `CODEX_HOME`; do not assume it is the default if the user has customized it.
3. Proceed with the native plugin only if the installed Codex version meets the documented minimum.
4. Install the marketplace and plugin using the official commands above; verify with `codex plugin list --json`.
5. Restart Codex, inspect `/plugins` and `/hooks`, and trust only reviewed hooks.
6. Invoke `$configure-ecc` and select a minimal set of useful workflows.
7. If hook runtime warnings occur, follow the official cache-check guidance for the exact installed plugin version and active cache. Do not run dependency installation or cache-repair commands blindly.
8. Add project-specific AGENTS.md guidance to each repository.
9. Record versions and verification results; update deliberately rather than automatically.

## Boundaries

- No production server changes during ECC adoption.
- No changes to WhatsApp auth/session directories or project credentials.
- No broad permission grants or automatic deployments.
- Do not treat an ECC skill or agent recommendation as authority to bypass project instructions or user approval.
- Review updates before accepting behavior changes.
- Do not claim the plugin is installed until the local Codex registration and a harmless invocation are verified.

## Expected benefits

Consistent planning, code review, testing discipline, security review, debugging, and documentation across three independent projects, while preserving each project's distinct requirements and deployment controls.

## References

- Official ECC repository and Codex plugin guide: https://github.com/affaan-m/ECC
- ECC Codex plugin README: https://github.com/affaan-m/ECC/blob/main/.codex-plugin/README.md
- OpenAI Codex documentation: https://developers.openai.com/codex/
- Project-specific instructions: `AGENTS.md`
