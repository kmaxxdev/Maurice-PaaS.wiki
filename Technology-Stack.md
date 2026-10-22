# Technology stack

| Layer | Choice | Why |
|---|---|---|
| OS | Fedora Server or RHEL-like (AlmaLinux/Rocky) | Freshest Podman and Quadlet, native support |
| Runtime | Podman 5.x, crun, netavark, aardvark-dns | Rootless, DNS by name, fast start |
| Orchestration | `systemd --user` + Quadlet | Restarts, dependencies, auto-update with rollback |
| Agent | Go, `github.com/containers/podman/v5/pkg/bindings`, D-Bus systemd | Full libpod API, single binary |
| Control plane | Go or NestJS + PostgreSQL | Decide before Alpha (see [[Open Decisions]]) |
| UI | SolidStart / React | Shared stack with current projects |
| Proxy | Caddy (admin API), optional HAProxy | Auto TLS, on-demand TLS, hot config |
| Registry | zot or distribution | Light local OCI registry |
| Backups | restic + rclone, `pg_dump`, `clickhouse-backup` | Dedup, encryption, any S3 |
| Logs | journald | Rotation and rate limiting out of the box |
| AI | Vercel AI SDK or LiteLLM; MCP server | Any provider by key, single access path for clients |
| Dev environment | toolbx / distrobox, tmux or zellij, SSH | Mutable container with shared home, persistent sessions |

