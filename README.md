# Redis Cluster Lifecycle Tool

A CLI tool wrapping Ansible to provision, operate, and perform a zero-downtime
rolling upgrade of a 6-node Redis Cluster (3 masters + 3 replicas).

## Prerequisites

- Docker Engine (or Podman) — container runtime
- Ansible 2.14+
- SSH key pair for Ansible to access containers

`./redis-tool` checks for these automatically before running any command.

## 1. Bring up the infrastructure

```bash
# Generate SSH key (one-time)
ssh-keygen -t ed25519 -f ~/.ssh/redis_cluster_key -N ""
cp ~/.ssh/redis_cluster_key.pub infra/

# Build and start 6 containers — Docker
cd infra
docker compose up -d --build

# Build and start 6 containers — Podman (equivalent)
cd infra
podman compose up -d --build
# or, if using the standalone podman-compose package instead of the
# Podman v4+ built-in `podman compose` plugin:
podman-compose up -d --build
```

This creates 6 Ubuntu 24.04 containers (`redis-node-1`..`6`) on a static
subnet `10.10.0.11`-`10.10.0.16`, each running sshd with key-based auth
configured for an `ansible` user. `redis-tool` auto-detects whichever
runtime (`docker` or `podman`) is available on the host and uses it for
all subsequent commands — see `check_prereqs()` in `redis-tool`.

## 2. Run redis-tool commands

All commands run from the `submission/` directory.

```bash
# Provision: install Redis, configure cluster mode, form the cluster,
# and print real cluster topology (masters/slots, replicas/mapping)
./redis-tool provision --version 7.0.15 --masters 3 --replicas-per-master 1

# Seed 1000 deterministic key-value pairs
./redis-tool data seed --keys 1000

# Verify data integrity (SHA256 checksum comparison) — standalone check
./redis-tool data verify

# Show cluster status: role, version, slot range, key count, memory
# per node, grouped under MASTERS / REPLICAS, with real container IPs
./redis-tool status

# Rolling upgrade to 7.2.6 with zero downtime
# (exits cleanly with no action if all nodes are already on the target version)
./redis-tool upgrade --target-version 7.2.6 --strategy rolling

# Full post-upgrade verification (5 checks)
./redis-tool verify --full
```

## Rolling Upgrade Strategy

The upgrade follows this sequence to guarantee zero client-visible downtime:

1. **Pre-flight checks**: confirm `cluster_state:ok`, confirm current version
   differs from target, run a data integrity baseline (`data verify`).

2. **Upgrade replicas first, one at a time**: stop Redis → install target
   version → restart with the same config → wait for
   `master_link_status:up` → confirm `cluster_state:ok` before moving to
   the next replica. Replicas carry no write traffic for their slot range,
   so upgrading them first is safe and zero-impact.

3. **Upgrade masters one at a time, via failover**: for each master,
   `CLUSTER FAILOVER` is issued on its (already-upgraded) replica, which
   promotes it to master with zero data loss. The old master — now a
   replica — is stopped, upgraded, and restarted, then rejoins the cluster
   as a replica of its former replica. `cluster_state:ok` is verified after
   each node before proceeding. The replica-to-fail-over-to is discovered
   dynamically by parsing live `cluster nodes` output rather than assuming
   a fixed IP mapping, since topology shifts after each failover.

4. **Post-upgrade verification**: `data verify` re-confirms all 1000 keys
   (1000/1000 PASS), and `status` confirms all 6 nodes report the target
   version.

At every step, at least 2 of the 3 slot ranges remain fully served by an
up-to-date node, and the third is briefly served by its (already-upgraded)
former replica during failover — so no slot range is ever unavailable.

## Why build Redis 7.2.6 from source

Ubuntu 24.04's APT repository ships Redis 7.0.15, and the official
`packages.redis.io` APT repository does not publish 7.2.6 for Ubuntu 24.04
(only 7.4.x/8.x are available). To meet the exact-version requirement for
7.2.6, the upgrade role downloads, compiles, and installs Redis 7.2.6 from
source (`download.redis.io/releases/redis-7.2.6.tar.gz`) on each node
during its upgrade step.

## Assumptions and Trade-offs

- **Ansible connects via `localhost` + mapped SSH ports** (2221-2226)
  rather than directly to container IPs, since the host cannot route to
  the Docker bridge subnet (`10.10.0.0/24`) directly. The Redis Cluster
  itself communicates over `10.10.0.x` (the container network), and `status`
  and `provision` now display these real cluster-internal IPs directly,
  parsed live from `cluster nodes` rather than showing `localhost`.
- **Containers have no init system (no systemd)**. Redis is started via
  `daemonize yes` and managed directly with `redis-cli shutdown` /
  `redis-server` rather than `systemctl`.
- **Provisioning is idempotent**: re-running `provision` detects an
  existing cluster (`cluster_known_nodes > 1`) and skips `--cluster create`,
  only restarting Redis with the current config. It also reprints the
  current real topology (masters/slots, replicas/mapping) every run.
- **Upgrade is idempotent with a clean exit**: `redis-tool` checks the
  current Redis version on the cluster before invoking the upgrade
  playbook. If all nodes are already on the target version, it prints
  "All nodes already running `<version>`. Nothing to upgrade.", logs the
  skip, and exits 0 — no Ansible run, no destructive action, no error exit
  code.
- Data seed/verify run from `redis-node-1` using `redis-cli -c` (cluster
  mode), which transparently follows `MOVED` redirects so writes/reads
  land on the correct master per hash slot — this is how 1000 keys end up
  distributed (~333/324/343) across the 3 masters.
- **Every `redis-tool` command logs a structured JSON entry** to
  `logs/cluster.log` (timestamp, action, result), appended on each run —
  see "Structured Logging" below.

## Structured Logging

Every `redis-tool` command (`provision`, `status`, `data seed`,
`data verify`, `verify --full`, `upgrade`) appends one JSON line to
`logs/cluster.log` after it completes:

```json
{"timestamp":"2026-06-17T07:16:03Z","action":"status","result":"success"}
{"timestamp":"2026-06-17T07:16:59Z","action":"data_verify","result":"success"}
{"timestamp":"2026-06-17T07:28:44Z","action":"upgrade","result":"skipped_already_current"}
```

`result` is one of `success`, `failure`, or (for `upgrade` only)
`skipped_already_current` when the idempotency check short-circuits the
run. The log is append-only and accumulates a full history of every
command run against the cluster.

## Known Limitations

- The `--version` flag on `provision` is not currently wired to the
  installed Redis version — the actual version installed is controlled by
  `roles/redis/defaults/main.yml` (`redis_version`). Passing
  `--version 7.0.15` does not override this; it's accepted but currently a
  no-op. Worth fixing in a future pass by threading the flag through as an
  `-e` extra-var to the provision playbook.
- The upgrade builds Redis from source, which takes several minutes per
  node (compile time) — there is no progress bar during compilation,
  only Ansible's per-task output.
- Stretch goals S1 (scale out), S2 (scale in), and S3 (rollback) are not
  implemented.
- `data seed` is not a true no-op on re-run: it will overwrite existing
  keys with the same deterministic values (harmless, but re-seeding is not
  skipped if data already exists).

## Project Structure

```
submission/
├── redis-tool              # CLI entrypoint (Bash) — provision/status/data/upgrade
│                            #   commands, prereq checks, idempotency short-circuit
│                            #   for upgrade, and structured JSON logging
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/hosts.ini
│   ├── playbooks/
│   │   ├── provision.yml       # install + form cluster + print real topology
│   │   ├── status.yml          # parsed per-node status report (role/version/
│   │   │                       #   slots/keys/memory), real IPs, MASTERS/REPLICAS
│   │   ├── seed.yml
│   │   ├── verify.yml          # standalone data verify (`data verify`)
│   │   ├── verify_full.yml     # full 5-check verification (`verify --full`)
│   │   ├── upgrade.yml         # rolling upgrade, dynamic failover-target discovery
│   │   └── templates/
│   │       ├── status_report.j2     # renders the status table from cluster nodes
│   │       └── topology_report.j2   # renders post-provision topology
│   └── roles/
│       ├── redis/              # install, configure, start Redis
│       └── redis_upgrade/       # build & install target Redis version from source
├── infra/
│   ├── Containerfile
│   └── compose.yml
├── logs/
│   └── cluster.log          # structured JSON log, one line per command run
├── output/                  # captured command outputs
└── README.md
```
