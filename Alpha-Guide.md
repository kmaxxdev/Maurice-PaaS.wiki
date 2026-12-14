# Alpha guide (retired)

This page described the October 2026 Alpha: no authentication, no edge, one environment per workspace, host ports chosen by hand. Most of that has changed, and the user documentation now lives in the repository, versioned with the code:

| Guide | |
|---|---|
| [Concepts](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/concepts.md) | workspaces, environments, projects, services, plans, port blocks, the edge |
| [Installation](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/installation.md) | requirements, `host prepare`, first login |
| [Services](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/services.md) | image and build sources, env, secrets, references, health checks |
| [Deploys](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/deploys.md) | deploy plans, change detection, rebuilds |
| [Edge](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/edge.md) | routes, domains, TLS |
| [Backups](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/backups.md) | PostgreSQL backups to S3, verify, restore |
| [Auth](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/auth.md) | users, roles, tokens, CLI tiers, audit |
| [Operations](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/operations.md) | upgrades, disk, troubleshooting |
| [CLI reference](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/cli-reference.md) | generated from `--help` |

The Alpha screenshots that were on this page show the old UI and will be retaken after the visual pass (#13).
