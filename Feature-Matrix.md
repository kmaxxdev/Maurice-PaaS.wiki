# Feature matrix by stage

| Area | Alpha | MVP | Beta | Release |
|---|---|---|---|---|
| Workspaces / users | create, delete, subuid, linger | resource limits, cpuset, panel roles, audit | dev workspace, SSH, toolbx | regression, docs |
| Deploy | from image and Dockerfile, restart | blue-green, rollback, webhook, registry | dev → prod by digest, agent plans | upgrades without downtime |
| Network / ports | in-workspace DNS, closed ports, explicit publish | cross-workspace links, multiple IPs | Cloudflare tunnels | — |
| Proxy / domains | — | Caddy, TLS, wildcard, domain → IP | — | HAProxy L4 if needed |
| Secrets / env | podman secret, `{{...}}` references | DB roles, rotation | agent sees names only | — |
| Logs / alerts | journald in UI, limits | Telegram notifications | AI triage, Telegram bot | — |
| Telemetry | podman stats | VictoriaMetrics, per-workspace/service charts, deploy markers | VictoriaLogs, workspace feed with tasks | retention, threshold alerts |
| Backups | — | S3 on schedule, restore | dev backups | restore regression |
| Service catalogue | — | Postgres, ClickHouse, Dragonfly, RabbitMQ, MinIO | additions on request | version updates |
| AI / MCP | — | — | MCP, agent, deploy map, validator ↔ agent | — |
| Validation | env, ports, references, Quadlet dry-run | state drift, reconcile | agent plan dry-runs | — |
| Remote development | — | — | dev image, code-server, Entire, tunnels | image updates |
| Task tracker | — | — | Plane built in, auto-project per workspace, agent as author, widget | Jira/Linear drivers |

