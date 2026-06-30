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

Ships `files/rules/node-exporter.yml` — a minimal core of host alerts (NodeExporterDown,
HighCpu, HighMemory, OutOfDiskSpace, FilesystemReadOnly, HighLoadAverage, OomKillDetected).
The `env` label is injected via `-external.label`, not hardcoded in rules.
