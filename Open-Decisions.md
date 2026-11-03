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
| Edge | Two tiers: rootful host Caddy for TLS and domains, rootless workspace edge (Caddy) per environment that owns routes, expose and traffic switching | [ADR-009](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/009-two-tier-edge.md) |
| Zero-downtime and canary | Template unit per version; blue-green and canary are weights on a workspace edge route, sticky by cookie | [ADR-010](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/010-blue-green-and-canary-as-route-weights.md) |
| Auth | Local accounts (argon2id), HttpOnly sessions, scoped tokens, roles admin / operator / viewer, audit on every apply; OIDC later | [ADR-011](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/011-local-accounts-sessions-and-scoped-tokens.md) |
| Environments and ports | dev / staging / prod inside one workspace, each with its own network and secrets; one contiguous host port block per workspace | [ADR-012](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/012-environments-and-port-blocks.md) |

## Still open

| Question | Options | Decide by |
|---|---|---|
| Is HAProxy L4 needed | Only for DDoS / raw TCP traffic; otherwise an extra component | MVP, based on load |
| Rootful services (nodes, ClickHouse) | Manage through the panel as *external* units or keep outside the panel | MVP |
| Plan storage format | JSON diffs in the DB vs a git repository of generated units | MVP |
| LLM for log triage | Haiku / provider mini models / local CPU model | Beta |
| Default tracker | Plane self-hosted (chosen); Jira/Linear as external drivers | Beta |

**Systemic risks.** One server is a single point of failure for everything,
including the panel: backups of panel state and a documented manual recovery
are mandatory. Rootless Podman is less battle-tested under heavy network load
than rootful — such services stay rootful. The Quadlet-panel ecosystem is young
(Rookery, quadletman, quadlet_manager, Rivetr); nothing Coolify-grade on Quadlet
exists, so much will be built here, with those projects serving as references
for the agent and compose import.

