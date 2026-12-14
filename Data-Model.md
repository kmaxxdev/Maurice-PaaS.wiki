# Data model

The tables as they are in `main` (migrations in [`crates/maurice-db/migrations`](https://github.com/kmaxxdev/Maurice-PaaS/tree/main/crates/maurice-db/migrations)), then the entities that are planned. The API shape of each is in [`proto/maurice/v1`](https://github.com/kmaxxdev/Maurice-PaaS/tree/main/proto/maurice/v1); what they mean for a user is in the [concepts guide](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/concepts.md).

## In the code

| Table | Key fields | Notes |
|---|---|---|
| **workspaces** | `name`, `unix_user`, `uid`, subuid range, `home`, `port_block_start`, `port_block_size`, `cpu_slice` | Isolation and host-port boundary; blocks cannot overlap ([ADR-012](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/012-environments-and-port-blocks.md)) |
| **environments** | `workspace_id`, `name` (dev / staging / prod) | Own Podman network, services, secrets; apply policy follows the name |
| **projects** | `workspace_id`, `name`, `git_repo`, `git_ref`, `git_key_secret` | A repository; one ref shared by all environments today |
| **services** | `environment_id`, `project_id`, `name` (alias, unique per environment), `kind` (stateless / stateful), `image_ref` or `dockerfile` + `build_context`, `build_args`, `build_inputs`, `build_target`, health fields, `command`, `ulimits`, `cpu`, `memory_bytes`, `restored_from` | Defaults (health, data directory) are computed at render time, not stored |
| **ports** | `service_id`, `container_port`, `published`, `host_ip`, `host_port` | Direct publish; host port inside the workspace block |
| **env_vars** | `service_id`, `key`, literal / reference (`{{postgres.url}}`) / secret | Credential-bearing references become podman secrets `ref-<env>-<svc>-<field>` at apply time |
| **secrets** | `workspace_id`, `environment_id` (null = shared), `name`, `version`, sealed value | Pushed to `podman secret`; only names reach units |
| **plans** | `workspace_id`, `changes`, `findings`, `destructive`, `created_by`, `expires_at`, `applied_at`, `discarded_at` | Every change is a plan first; plans expire |
| **deployments** | `service_id`, `plan_id`, `git_sha`, `image_digest` (holds the image reference until the registry exists), `status`, `input_hash`, `inputs`, `input_commit`, `image_ref`, `build_reused` | History; change detection compares input hashes |
| **routes** | `service_id`, `container_port`, `block_port`, `visibility` (public / internal) | A route on the workspace edge ([ADR-009](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/009-two-tier-edge.md)) |
| **domains** | `route_id`, `name`, `public_ip`, `tls_mode` (auto / internal / off) | Generates the host edge config |
| **users**, **sessions**, **tokens**, **audit** | login, argon2id hash, role; cookie session with idle expiry; token scopes, workspaces, `human`; principal, action, target, tier, outcome | [ADR-011](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/011-local-accounts-sessions-and-scoped-tokens.md) |
| **backup_targets**, **backup_policies**, **backups**, **backup_jobs** | per-workspace bucket with sealed credentials; schedule and retention per service; one row per dump with manifest and verify result; run / verify / restore jobs | [ADR-013](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/013-postgres-backups-to-s3.md) |

## Being integrated (`feat/compose-groundwork`)

| Table / field | Notes |
|---|---|
| **variables** | plain values per workspace or environment, used as `${NAME}` in template env values (#43) |
| **volumes** | named volumes per service (#44) |
| **service_deps** | `depends_on` with started / healthy / completed (#44) |
| `services.kind = job`, `services.hardening`, `env_vars` template values | #43, #44 |

## Planned

| Entity | Notes |
|---|---|
| **project_environments**, **project_deploys** | per-environment ref and compose files; one row per project deploy (#45, #47) |
| **git_hooks**, **deliveries**, **triggers** | webhook receiver and trigger rules (#26, #40) |
| **InstanceSet** | blue-green and canary sets on a route; the shape is open (#24, #36) |
| **Link** | named cross-workspace references, visible and revocable (#30) |
| **DbUser** | admin / app / readonly roles per database service, rotation (#28) |
