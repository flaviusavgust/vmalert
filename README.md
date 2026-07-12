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

The role ships **no rules** — they are project-specific and live in the project repo.
Put them in `<playbook_dir>/files/rules/*.yml` (override with `vmalert_rules_src_dir`).

Every `*.yml` found there is deployed to `vmalert_rules_dir`; files in that directory that the
project no longer provides are removed. vmalert runs with `-rule=<dir>/*.yml`, and rules are
validated with `-dryRun` before the service is (re)started.

The `env` label is injected via `-external.label`, so don't hardcode it in rules.

```
ansible/
├── playbook.yaml
└── files/rules/
    ├── node-exporter.yml
    └── postgres-exporter.yml
```
