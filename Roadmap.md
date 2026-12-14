# Roadmap

Four stages. Each stage has a purpose, a scope, done criteria and the main
risks. Checkboxes track progress; the live state is on the
[task board](https://github.com/users/kmaxxdev/projects/1) and in the
[README](https://github.com/kmaxxdev/Maurice-PaaS#features).

**State on 14 December 2026:** Alpha is done. MVP is in progress: wave 1 and
PostgreSQL backups are in `main`; the order of the rest changed after the
[compose / change detection design note](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/notes/design-compose-triggers-change-detection.md),
because deploying the owner's compose-style projects comes first.

### Alpha — the core works

**Purpose.** Prove that panel → agent → Quadlet → rootless Podman works on a
real server and can already replace manual config copying. The UI is simple but
honest: containers, logs and network are visible. No AI, no proxy, no backups.

**Scope**

- [x] Create / delete a workspace with the full system-user lifecycle (see [[Architecture]], Isolation and users).
- [x] Service from a ready image and service from a Dockerfile in a git repo
      (clone by key, `podman build`, tag by SHA).
- [x] Quadlet generation (`.container`, `.network`, `.volume`) applied through
      the agent; the resulting unit is viewable in the UI.
- [x] Operations: deploy, restart, stop, delete; systemd status and health view.
- [x] journald logs in the UI filtered by service; journald limits configured.
- [x] Workspace network with DNS by name; internal ports closed by default;
      explicit publish on `127.0.0.1` or a chosen IP.
- [x] Secrets: entered in the UI, stored encrypted in the DB, delivered via
      `podman secret`; env vars with `{{service.field}}` references.
- [x] Deterministic validator: env syntax, unresolved references, port
      conflicts, unknown hostnames, Quadlet generator dry-run.
- [x] Minimal UI: workspaces → projects → services, service card, logs, action
      buttons; `podman stats` in the service card.

**Done criteria**

- [x] Any current project comes up through the panel from scratch without SSH
      (a real seven-service project on the dev VM, entirely through `marik`).
- [x] Server reboot: every service comes back on its own (linger + systemd).
- [x] Deleting a workspace leaves no users, files or subuid entries on the host.
- [x] No port is reachable from outside without the explicit `published` flag.

**Main risks**

- Rootless pitfalls: subuid for system users, `XDG_RUNTIME_DIR`, socket
  permissions. Time is budgeted for debugging.
- Agent as root: minimise the surface — only the listed operations, no
  arbitrary shell.
- Temptation to build a pretty UI right away. Alpha UI is functional, nothing more.

### MVP — fit for production

**Purpose.** The critical layer is solid: domains, TLS, zero-downtime deploy,
notifications, backups. The panel fully replaces Coolify for current projects
and becomes the main operations tool.

**Scope**

*Wave 1, on the internet*

- [x] Environments dev / staging / prod inside a workspace; one contiguous host
      port block per workspace (ADR-012).
- [x] Authentication: local accounts, sessions, scoped tokens, roles admin /
      operator / viewer, audit log (ADR-011).
- [x] Edge in two tiers: host Caddy for TLS and domains, workspace edge for
      routes and expose (ADR-009); domain → service; public IP per domain.
- [ ] TLS through ACME verified on a real public domain (#57).
- [ ] Wildcard certificates via DNS-01.

*Deploying real projects (moved ahead)*

- [x] Health checks in Quadlet (`HealthCmd`, `HealthOnFailure`, `Notify=healthy`)
      with defaults for known images; command, ulimits, build args and context.
- [x] `{{service.field}}` references with credentials delivered as podman secrets.
- [x] Change detection: per-project git mirror, commit pinned at plan time,
      content-hash image tags, reuse, `--rebuild`, no-op deploys (#41).
- [x] Variables and template values; dependencies, jobs, volumes, hardening
      (#43, #44, merged 2026-12-14).
- [ ] Project deploy, sync and full (#45); compose import (#46) and linked
      compose projects (#47).
- [ ] Auto-deploy: webhook receiver (#26), trigger rules (#40), deploy page (#48).

*Wave 2, deploy properly*

- [ ] Blue-green deploy for stateless services with rollback (#24); restart
      mode for stateful services (works today).
- [ ] Canary track in prod (#36); promote between environments (#37).
- [ ] Local registry; images deployed and promoted by digest (#25).

*Wave 3, data*

- [x] Backups of PostgreSQL to S3: manifest, verify by restore, restore to a
      scratch copy or in place, schedules and retention (ADR-013).
- [ ] Backups verified on AWS S3 / R2 (#53); other engines (#55); the panel
      database (#59).
- [ ] Service catalogue: Postgres, ClickHouse, Dragonfly, RabbitMQ, MinIO
      templates with generated passwords (#27).
- [ ] Database users: admin / app / readonly roles; rotation with dependent
      restarts (#28, #50).
- [ ] Internal links between workspaces, `{{shop.web.url}}` (#30); internal
      routes exist.

*Wave 4, operate*

- [ ] Telegram notifications (#31).
- [ ] Telemetry with VictoriaMetrics and charts (#32).
- [ ] Resource limits, slices, drift detection (#33).
- [ ] Export / import an installation (#38); named networks with fixed
      subnets (#39).

**Done criteria**

- [ ] All production projects migrated from Coolify; Coolify switched off.
- [ ] Redeploying a stateless service under load produces no client-side errors
      given correct graceful shutdown.
- [x] Postgres restore from an S3 backup verified on a test workspace (dev VM;
      cloud providers still to check, #53).
- [ ] No application uses an admin database connection string.
- [ ] A service crash reaches Telegram within one minute.

**Main risks**

- Panel state vs. real systemd drifting apart (someone edited a unit by hand).
  Needs reconcile and a drift warning.
- DNS alias switching vs. connection caches in clients. Must be tested on real
  services with connection pools.
- Caddy configuration must be rebuildable from the panel's tables after a
  restart (done: both edges are driven by config files and `caddy reload`).

### Beta — the full feature set

**Purpose.** On top of a stable core: MCP, the built-in agent, remote
development and integrations. Features are integrated, exercised and adjusted;
some may be cut based on real use.

**Scope**

*MCP server and external API*

- [ ] MCP server over the panel API: read tools (workspaces, services, units,
      networks, ports, logs, deployments) and planning tools (`plan_deploy`,
      `plan_env_change`, `plan_publish_port`).
- [x] Tokens with scopes read / plan / apply bound to workspaces. `apply` for
      prod is issued to humans only (done in MVP wave 1).
- [ ] Claude Code and other MCP clients connect directly to the server.

*Built-in agent*

- [ ] Chat in the panel; any provider key; model selection.
- [ ] Tools only through MCP; secret values are unreachable; repositories are
      cloned into a sandbox.
- [ ] Scenario *"study the repository and draw a deployment map"*: parse
      compose / Dockerfile / `.env.example` / monorepo graph → plan of
      services, links and ports → validator ↔ agent loop → plan for approval.
- [ ] Protection against prompt injection from repositories and logs: plan-only
      mode, explicit apply confirmation.

*Remote development*

- [ ] Dev workspace: same user mechanism, `env=dev`, own cpu slice, direct SSH
      into the user.
- [ ] Dev image (headless Ubuntu: Neovim, tmux/zellij, Claude Code, language
      toolchains, code-server, Entire) via toolbx/distrobox with a shared home
      (see [[Remote Development]]).
- [ ] Agent tool *"link to file/line"* opening code-server in the browser or VS
      Code over SSH.
- [ ] Agent session history via Entire; checkpoint linked to a deployment (see [[Agent Memory]]).
- [ ] The agent may apply changes itself in dev; in prod — plan only.
- [ ] Cloudflare tunnels as a panel tool: `cloudflared` per workspace, routes
      via API; the Cloudflare token is never given to the agent.
- [ ] dev → prod promotion: one button, same image digest, prod bindings
      substituted, plan and confirmation.

*Observability and Telegram*

- [ ] Log triage: code-level filter (level, patterns, dedup) → a cheap model
      answers "is there a critical error" → alert.
- [ ] Telegram bot with voice input (STT), read-only tools via MCP, log sent as
      a file; ID allowlist; mutating actions only via a confirmation button.
- [ ] VictoriaLogs with a collector: search by workspace/service/env/version
      labels; unified workspace feed with Plane tasks (see [[Telemetry]]).

*Task tracker*

- [ ] Plane as a platform service created together with Maurice; creating a
      workspace auto-creates and links a Plane project. Tracker abstraction with
      drivers (Plane default, Jira and Linear optional).
- [ ] Agent as task author: creates, links to epics, moves statuses, creates
      sprints; the human confirms and edits.
- [ ] Workspace card widget: in progress, opened/closed this week, backlog growth.

**Done criteria**

- [ ] A new project from a repository is deployed by the agent into a dev
      workspace without manual config edits; the prod plan passes without fixes.
- [ ] A developer works for a week only in a dev workspace on the server
      (SSH + Claude Code); the laptop reboots with no consequences.
- [ ] One Telegram message yields a server status answer and the log file of
      the requested service.
- [ ] The Release feature list is frozen after Beta; the excess is cut.

**Main risks**

- An agent with apply rights in dev can still damage dev data; backups are
  needed in dev too.
- LLM cost on logs of chatty services — mandatory prefilter and limits.
- Scope creep: integrations and dashboards eat time without adding value to the core.

### Release — stabilisation

**Purpose.** Everything that survived Beta works predictably. Further work is
bugs, Podman and template updates, new features on request.

**Scope**

- [ ] Documentation: installation, security model, Quadlet generation format,
      API/MCP, disaster recovery. User guides exist in `docs/`; security model,
      unit format and disaster recovery are still missing.
- [ ] Panel and agent upgrade procedure without downtime of managed services
      (the panel is not a runtime dependency).
- [ ] Podman version compatibility matrix; tests for Podman upgrades
      (auto-update, Quadlet syntax).
- [ ] Regular catalogue template updates (Postgres, ClickHouse versions, ...)
      and dev-environment image updates.
- [ ] Core regression tests: workspace creation, deploy, blue-green,
      backup/restore, deletion.
- [ ] Release process: changelog, versioning, panel rollback plan.

**Done criteria**

- [ ] One month of operation without panel-caused incidents.
- [ ] Any host incident is recoverable from the documentation without knowing
      panel internals.
- [ ] A minor Podman upgrade passes the checklist without manual unit edits.

