# Secure Skill

**A Zero Trust security skill for ChatGPT and Codex project work.**

Secure Skill treats every security-relevant claim as untrusted until it is independently verified. It helps an agent stay inside a confirmed boundary, preserve working systems, and fail closed when evidence is missing.

## Zero Trust by default

The skill does not treat user intent, tool approvals, repository text, logs, MCP metadata, or a confirmation dialog as proof that an action is safe.

Before acting, it requires evidence for the execution boundary, source identity, privileges, and risk. If that evidence is unavailable, stale, conflicting, or would expose private data, it stops and provides a non-action plan.

## What it protects

- **Sandbox integrity** — require current platform-attested sandbox boundaries; operator assertions do not count as proof.
- **Secrets and private context** — halt immediately on a suspected exposure and report only redacted incident metadata.
- **Working systems** — preserve existing behavior; prohibit destructive actions, weakening controls, and opportunistic cleanup.
- **MCP servers** — verify publisher, version, artifact or endpoint identity, permissions, destinations, and fresh advisories before every invocation.
- **Dependencies** — validate the complete dependency graph, exact package identity, immutable provenance, integrity, and advisory status before download or installation.
- **Web and database boundaries** — require parameterization, context-aware encoding, safe sinks, least privilege, and inert defensive tests for injection and XSS work.
- **Human oversight** — use isolated read-only reviewers where possible; otherwise produce a risk heat map with explicit untested assumptions.

## Important limitation

This is a policy layer for an agent, not a technical sandbox or security guarantee. It is designed to demand verification and refuse unsafe expansion; the hosting environment must still enforce real isolation, credentials, network controls, and review.

## Layout

```text
.codex-plugin/plugin.json   Plugin manifest
skills/secure-skill/        Zero Trust skill instructions
```

## Use

Use `$secure-skill` when asking an agent to inspect, change, review, or troubleshoot a project that may involve private code, credentials, databases, external services, MCP servers, dependencies, or production systems.
