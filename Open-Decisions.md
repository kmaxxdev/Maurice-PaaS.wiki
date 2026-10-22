# Open decisions and risks

| Question | Options | Decide by |
|---|---|---|
| Control plane language | Go (single binary with the agent, native libpod bindings) or NestJS (faster UI/API, shared stack with current projects) | before Alpha |
| One root agent or an agent per user | Root agent with `machinectl` is simpler; per-user agent is safer but costlier to maintain | Alpha |
| Caddy vs Traefik | Caddy via admin API is runtime-independent; Traefik is convenient with labels but ties the proxy to Podman | MVP (leaning Caddy) |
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

