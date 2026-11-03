# Data model

| Entity | Key fields | Notes |
|---|---|---|
| **Workspace** | `name`, `unix_user`, `uid`, `subuid_range`, `home`, `port_block_start`, `port_block_size`, `cpu_slice` | Isolation, resource and host-port boundary ([ADR-012](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/012-environments-and-port-blocks.md)) |
| **Environment** | `workspace_id`, `name` (dev/staging/prod) | Own Podman network, services, secrets, workspace edge; apply policy follows the name |
| **Project** | `workspace_id`, `name`, `git_repo`, `git_key_id` | Groups services of one repository; shared by all environments |
| **Service** | `environment_id`, `project_id`, `name` (alias), `kind` (stateless/stateful), `image` or `build`, `template_id`, `resources`, `isolated` | `kind` selects the deploy strategy |
| **InstanceSet** | `service_id`, `name` (stable/canary), `deployment_id`, `weight` | Blue-green and canary are weights on the route ([ADR-010](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/010-blue-green-and-canary-as-route-weights.md)) |
| **Deployment** | `service_id`, `image_digest`, `git_sha`, `status`, `started_at`, `finished_at` | Version history, rollback target |
| **Port** | `service_id`, `container_port`, `published`, `host_ip`, `host_port` | Direct TCP publish; `host_port` must lie inside the workspace block |
| **Route** | `environment_id`, `service_id`, `container_port`, `block_port`, `visibility` (public/internal) | A route on the workspace edge; "expose" in the UI |
| **Domain** | `route_id`, `domain`, `public_ip`, `tls_mode` | Generates the host edge config |
| **Link** | `route_id`, `consumer_workspace_id` | `{{shop.web.url}}` in a consumer resolves to the internal route; visible and revocable |
| **Secret** | `scope` (workspace/service), `name`, `encrypted_value`, `version` | Value goes into `podman secret` |
| **EnvVar** | `service_id`, `key`, `value` or `ref` (`{{postgres.url}}`) | References are resolved by the panel, not by a human |
| **DbUser** | `service_id` (the DB), `role` (admin/app/readonly), `secret_id` | Password rotation restarts dependents |
| **BackupJob** | `service_id`, `schedule`, `target` (S3), `retention`, `last_status` | systemd timer |
| **User / Session** | `login`, `password_hash`, `role` (admin/operator/viewer); session: `user_id`, `expires_at` | [ADR-011](https://github.com/kmaxxdev/Maurice-PaaS/blob/main/docs/decisions/011-local-accounts-sessions-and-scoped-tokens.md) |
| **Token** | `scopes` (read/plan/apply), `workspace_ids`, `owner`, `human` | For API, MCP, Telegram; apply on prod and staging needs `human` |
| **Audit** | `principal`, `plan_id`, `tier`, `outcome`, `at` | One row per apply |

