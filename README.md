# vmalert

Runs **vmalert** (the alerting engine of the VictoriaMetrics ecosystem) as a systemd service.
Evaluates alerting/recording rules against VictoriaMetrics and forwards firing alerts to Alertmanager.

The `vmalert-prod` binary is shipped by the `victoriametrics-single` role (vmutils tarball); this
role only configures the service, deploys rule files and manages the systemd unit. Run after
`victoriametrics-single`.

## Parameters

See [defaults/main.yml](./defaults/main.yml).

| Parameter | Description | Default |
|---|---|---|
| `vmalert_binary` | Path to vmalert binary | `/usr/local/bin/vmalert-prod` |
| `vmalert_listen_addr` | HTTP listen address | `127.0.0.1:8880` |
| `vmalert_datasource_url` | VictoriaMetrics query URL | `http://127.0.0.1:8428` |
| `vmalert_remote_write_url` | URL to persist alert state / ALERTS series | `http://127.0.0.1:8428` |
| `vmalert_remote_read_url` | URL to restore alert state on restart | `http://127.0.0.1:8428` |
| `vmalert_notifier_url` | Alertmanager URL | `http://127.0.0.1:9093` |
| `vmalert_evaluation_interval` | Rule evaluation interval | `30s` |
| `vmalert_rules_dir` | Directory with rule files (`*.yml`) | `/etc/vmalert/rules` |
| `vmalert_external_labels` | Labels added to every alert (e.g. `env`) | `{env: stage}` |

## Rules

Every `files/rules/*.yml` file is deployed to `{{ vmalert_rules_dir }}` (vmalert is started with
`-rule=<dir>/*.yml`), so adding a new rule file to the role is enough — no task changes needed.
Rules are validated with `vmalert -dryRun` before the service is (re)started.

The `env` label is injected via `-external.label`, not hardcoded in rules.

| File | Alerts |
|---|---|
| `node-exporter.yml` | Host core: `NodeExporterDown`, `HostHighCpuLoad`, `HostHighMemoryUsage`, `HostHighLoadAverage`, `HostOutOfDiskSpace`, `HostFilesystemReadOnly`, `HostOomKillDetected` |
| `postgres-exporter.yml` | PostgreSQL: `PostgresExporterDown`, `PostgresDown`, `PostgresReplicaDisconnected`, `PostgresReplicaPromoted`, `PostgresReplicationLagBytes`, `PostgresTooManyConnections`, `PostgresDeadlocks`, `PostgresLongRunningTransaction` |
| `certificates.yml` | Certificate/licence expiry (via `date-metric-exporter`): `CertificateExpired`, `CertificateExpiringCritical`, `CertificateExpiringSoon`, `DidLicenseExpiringSoon`, `DateMetricTargetDown` |

### postgres-exporter: required target labels

Replication alerts rely on a `pg_role` label set in the Prometheus scrape config, because a
standalone server legitimately has no replica and would otherwise alert forever:

| `pg_role` | Meaning | Replication alerts |
|---|---|---|
| `primary` | master that **must** have a streaming replica | `PostgresReplicaDisconnected` |
| `replica` | standby | `PostgresReplicaPromoted` |
| `standalone` | single server, no replica by design | none |

Rules that don't depend on replication (`pg_up`, connections, deadlocks, long transactions)
apply to all targets regardless of `pg_role`.
