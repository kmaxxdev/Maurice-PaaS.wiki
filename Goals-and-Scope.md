# Goals and scope

**Goal.** A deployment control panel with the convenience of Coolify, running on a
single powerful bare-metal server (reference: 48 cores, 256 GB RAM) that hosts
blockchain nodes, ClickHouse, databases and application services together.

**Pains we are solving.**

- Hand-delivering 10–15 containers: copied configs, typos in variables and
  brackets, network and port conflicts.
- Ports that are exposed by default and have to be closed by hand.
- No link between networks; hunting for internal IPs on the server.
- Logs that silently fill the disk.
- Admin database connection strings in every service instead of a proper role model.
- Remote development: the environment must live on the server and not depend on a laptop.
- `docker.sock` access, which equals root on a host holding keys and nodes.

**Out of scope.** Multi-server clusters, Kubernetes compatibility, a marketplace
with hundreds of templates, billing, multi-tenancy for external customers.
One server, one team, several workspaces.

