# Architecture Decision Records

An ADR is a short document that captures a decision, the context that
forced it, and what was given up to make it — so a future contributor (human
or agent) doesn't have to reverse-engineer the reasoning from a diff, and
doesn't accidentally re-litigate or undo a decision without knowing why it
was made.

## When to write one

Write an ADR when a change is **non-obvious and expensive to reverse** —
picking an auth strategy, a data model shape, a deployment topology, or
anything where a reasonable engineer could have gone a different direction
and you want the reasoning on record. Don't write one for routine features,
bug fixes, or anything where the code itself is the whole explanation.

## Format

Copy [`template.md`](https://github.com/niels-emmer/myace/blob/main/docs/adr/template.md). Keep it short — a good ADR fits on one
screen. Number sequentially, never renumber or delete a past ADR even if it's
superseded; add a new one and mark the old one's status as `Superseded by
ADR-00XX`.

## Index

| # | Title | Status |
|---|---|---|
| [0001](ADR-0001-canonical-ir-as-markdown-with-frontmatter) | Canonical IR as Markdown with YAML frontmatter | Accepted |
| [0002](ADR-0002-session-cookie-auth) | Session cookies (not JWT/localStorage) for the web session | Accepted |
| [0003](ADR-0003-ownership-based-authorization) | Ownership + visibility authorization, not RBAC/teams | Accepted |
| [0004](ADR-0004-github-export-via-rest-api) | GitHub export via REST API, not a local git clone/push | Accepted |
| [0005](ADR-0005-email-password-baseline-auth) | Email+password as the baseline auth method, SSO optional | Accepted |
| [0006](ADR-0006-encrypted-admin-editable-secrets) | Encrypted admin-editable secrets in the database | Accepted |
| [0007](ADR-0007-additive-user-role-column) | Additive `role` column alongside `is_admin` | Accepted |
| [0008](ADR-0008-collection-moderation-state-machine) | Collection moderation state machine replaces self-serve publish | Accepted |
| [0009](ADR-0009-manifest-based-drift-detection) | Local manifest file, not new server state, for drift detection | Accepted |
| [0010](ADR-0010-structured-handoff-field) | `handoff_to` field on agent artifacts, not a new join table | Accepted |
| [0011](ADR-0011-public-demo-sandbox) | A stateless, rate-limited public demo endpoint | Accepted |
| [0012](ADR-0012-manual-collection-freshness-verification) | Manual freshness verification, not automated content checking | Accepted |
| [0013](ADR-0013-post-hoc-unpublish) | Post-hoc unpublish for approved collections | Accepted |
| [0014](ADR-0014-public-pack-browsing) | Public read-only pack browsing (storefront allowlist) | Accepted |
| [0015](ADR-0015-pack-reference-freeze) | Referenced packs freeze to a snapshot when unavailable | Accepted |
| [0016](ADR-0016-companion-direct-apply) | Companion direct apply: preview-then-confirm local writes | Accepted |
| [0018](ADR-0018-public-read-only-mcp-server) | A public, read-only MCP server for packs | Accepted |
| [0019](ADR-0019-agent-level-permissions-no-shared-config) | Agent-level permissions, compiled into agent files only | Accepted |
