# Open decisions and risks

## Decided

| Decision | Outcome | Record |
|---|---|---|
| Control plane language | Rust, one Cargo workspace, one binary | [ADR-001](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/001-rust-for-control-plane-and-agent.md) |
| Agent model | One root agent with an operation whitelist | [ADR-002](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/002-single-root-agent.md) |
| Host OS | Ubuntu 26.04 LTS primary; Fedora and Debian 13 secondary; SELinux-aware generation kept | [ADR-008](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/008-ubuntu-lts-primary-host.md) |
| Panel database | PostgreSQL from day one | [ADR-004](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/004-postgresql-from-day-one.md) |
| API style | ConnectRPC over Protobuf | [ADR-005](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/005-connectrpc-api.md) |
| CLI safety tiers | `marik` / `maurice` / `maurice-odysseus-stella` over token scopes | [ADR-007](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/007-cli-safety-tiers.md) |
| UI | Solid SPA in the binary, own kit on Kobalte | [ADR-006](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/006-solid-spa-and-ui-kit.md) |
| Edge | Two tiers: rootful host Caddy for TLS and domains, rootless workspace edge (Caddy, one per workspace on every environment network) that owns routes and expose; both driven by config files and `caddy reload` | [ADR-009](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/009-two-tier-edge.md) |
| Zero-downtime and canary | Template unit per version; blue-green and canary are weights on a workspace edge route, sticky by cookie. **Not built, and the code went another way**: one unit per service, containers named by image version. To be revisited with #24 | [ADR-010](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/010-blue-green-and-canary-as-route-weights.md) |
| Auth | Local accounts (argon2id), HttpOnly sessions, scoped tokens, roles admin / operator / viewer, audit on every apply; OIDC later | [ADR-011](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/011-local-accounts-sessions-and-scoped-tokens.md) |
| Environments and ports | dev / staging / prod inside one workspace, each with its own network and secrets; one contiguous host port block per workspace | [ADR-012](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/012-environments-and-port-blocks.md) |
| Backups | PostgreSQL first: `pg_dump` in an exported snapshot streamed through the panel into rclone, row counts from the same snapshot, manifest, verify by restore, systemd user timers | [ADR-013](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/013-postgres-backups-to-s3.md) |
| Plan storage | Plans are JSON rows in the panel database (changes, findings, destructive flag, expiry); units on disk stay the runtime truth | code, no ADR |
| Change detection | Explicit input globs per built service, input hash over git object ids from a per-project partial mirror, `in-<hash>` image tags | [design note](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/notes/design-compose-triggers-change-detection.md), #41 |

## Still open

| Question | Options | Decide by |
|---|---|---|
| Is HAProxy L4 needed | Only for DDoS / raw TCP traffic; otherwise an extra component | MVP, based on load |
| Rootful services (nodes, ClickHouse) | Manage through the panel as *external* units or keep outside the panel | MVP |
| Compose projects | One-time import vs compose in the repository as the source of truth (recommended: both, import first), plus 15 more questions in §7 of the design note | before #46 / #47 |
| Deploy triggers | Webhooks vs the owner's own trigger idea (git push to Maurice, CI calling Maurice, polling) | before #26 |
| Blue-green shape | Template instances per image version vs a unit per version; dependencies must name a stable stem | before #24 |
| LLM for log triage | Haiku / provider mini models / local CPU model | Beta |
| Default tracker | Plane self-hosted (chosen); Jira/Linear as external drivers | Beta |

**Systemic risks.** One server is a single point of failure for everything,
including the panel: backups of panel state and a documented manual recovery
are mandatory. Rootless Podman is less battle-tested under heavy network load
than rootful — such services stay rootful. The Quadlet-panel ecosystem is young
(Rookery, quadletman, quadlet_manager, Rivetr); nothing Coolify-grade on Quadlet
exists, so much will be built here, with those projects serving as references
for the agent and compose import.

