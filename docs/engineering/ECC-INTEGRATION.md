# ECC integration plan

**Foundation:** Everything Claude Code (ECC), official source: https://github.com/affaan-m/everything-claude-code  
**Execution harness:** OpenAI Codex  
**Status:** Planned; installation and verification are separate tasks.

## Purpose
Use ECC as a shared engineering toolkit across Fairee.md, Vectra-XMD, and Jamrose. ECC provides reusable workflows and engineering practices; it is not a runtime dependency and does not combine the products.

## Shared versus project-specific
Shared Codex environment:
- Install the native ECC Codex plugin once in the active Codex environment, after inspecting current Codex version and plugin state.
- Curate useful skills for planning, architecture, code review, testing, security, debugging, and documentation.
- Review plugin hooks, tool permissions, MCP configuration, scripts, and assets before enabling them.
- Require explicit approval for privileged actions, merges, releases, and deployments.

Each repository:
- Keep its own AGENTS.md with product-specific instructions.
- Keep architecture decisions, dependencies, tests, secrets, and release lifecycle separate.
- Add project-specific skills only when a repeatable workflow is genuinely unique to that project.
- Do not copy ECC wholesale into each repository or install multiple overlapping Codex integration methods.

## Safe adoption sequence
1. Inspect official ECC source, release, Codex compatibility, plugin manifest, skills, hooks, scripts, MCP configuration, and dependencies.
2. Inspect Codex version, active CODEX_HOME, existing plugins, and configuration without changing anything.
3. Select the native Codex plugin path if supported by the installed Codex version.
4. Do not combine native plugin installation with the legacy Codex sync script.
5. Review permissions and hook behavior; enable only understood capabilities.
6. Verify plugin listing, cache integrity, and a harmless read-only skill invocation.
7. Add project-specific AGENTS.md guidance to each repository.
8. Record versions and verification results; update deliberately rather than automatically.

## Boundaries
- No production server changes during ECC adoption.
- No changes to WhatsApp auth/session directories or project credentials.
- No broad permission grants or automatic deployments.
- Do not treat an ECC skill or agent recommendation as authority to bypass project instructions or user approval.
- Review updates before accepting behavior changes.

## Expected benefits
Consistent planning, code review, testing discipline, security review, debugging, and documentation across three independent projects, while preserving each project's distinct requirements and deployment controls.

## References
- ECC: https://github.com/affaan-m/everything-claude-code
- Codex skills: https://learn.chatgpt.com/docs/build-skills
- Codex project guidance: https://learn.chatgpt.com/docs/agent-configuration/agents-md