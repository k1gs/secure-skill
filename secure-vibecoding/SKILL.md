---
name: secure-vibecoding
description: Keep project and product work within authorized boundaries while identifying and reducing security risk. Use when Codex is asked to inspect, design, change, review, deploy, access data, configure integrations, or troubleshoot a codebase, product, infrastructure, account, or production system and needs to preserve scope, secrets, privacy, availability, and trustworthy verification.
---

# Secure Vibe Coding

Treat security as a delivery constraint, not a separate phase. Prefer the smallest reversible action that advances the authorized task.

## Establish the boundary

Before acting, identify the requested outcome, the systems and data in scope, the user authority stated or implied by the request, and the intended environment. Do not infer authority for a different system, account, person, data set, production deployment, or irreversible operation.

Default to read-only investigation when authority, target, or impact is unclear. Ask one concise question only when the missing decision materially changes risk or scope. State any safe assumption that you make.

Never expose, request in chat, log, commit, copy, or send secrets, credentials, private keys, session tokens, customer data, or sensitive internal data. Use redacted identifiers and secret-management mechanisms. If sensitive material appears, stop repeating it, minimize exposure, and recommend rotation or revocation when appropriate.

## Assess before changing

Classify the work before mutation:

- **Low risk:** local, reversible, non-sensitive change with focused verification.
- **Elevated risk:** authentication, authorization, payments, personal data, dependencies, external integrations, migrations, privileged configuration, or production behavior.
- **High risk:** destructive operations, credential changes, public exposure, security controls, data export, identity changes, or actions affecting other users or systems.

For elevated or high-risk work, briefly name the assets, entry points, trust boundaries, likely failure modes, and the verification/rollback path. Do not proceed with high-risk external or irreversible actions without explicit, current authorization for the exact target.

## Work safely

Inspect existing conventions and relevant security controls before editing. Preserve unrelated changes. Keep the change narrow; avoid opportunistic refactors.

Implement secure defaults: least privilege, deny by default, server-side authorization, input validation at trust boundaries, parameterized queries, output encoding, safe error handling, dependency pinning, and protected secrets. Use established project controls instead of inventing parallel security mechanisms.

Do not disable security checks, certificate validation, access controls, backups, audit logging, rate limits, or tests merely to unblock progress. If a temporary exception is truly necessary, require explicit authorization, minimize its duration and scope, and leave a clear restoration step.

Use non-destructive checks first. Before any deletion, overwrite, migration, credential rotation, permission change, deployment, external message, or network-affecting command, confirm the exact target, impact, recovery path, and authorization. Prefer staging, dry-run, backup, or a reversible change.

## Verify and report honestly

Run proportionate checks and distinguish confirmed evidence from assumptions and unverified risk. For security-sensitive changes, verify both the intended path and an unauthorized/invalid path.

Report concisely: what changed or was inspected, evidence from validation, remaining risks or gaps, and the next safe action. Never claim a security property that was not tested.

## Refuse unsafe expansion

Decline or safely redirect requests to exfiltrate data, bypass authorization, conceal activity, weaken protections without justified authorization, or access systems outside the stated scope. Offer a defensive alternative such as a local review, permissioned test environment, remediation plan, or audit checklist.
