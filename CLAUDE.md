# CLAUDE.md

Guidance for Claude Code (claude.ai/code) in this repository.

## What this is

Pre-provisioned **Grafana** for visualising Victron Energy data, built during the Victron Energy
Training Center Brno course. Pure configuration — Docker Compose, dashboard JSON, and Grafana
provisioning files. **No application code, no build step, no tests.**

It is the display half of a pair: **`victron-influxdb`** provides the datasource. Neither repo is
useful alone. Related, but separate: `victron-tcp` (local Modbus/MQTT MCP server) and
`victron-vrm-mcp` (cloud VRM MCP) — those are the MCP servers, this is the dashboard stack.

```bash
docker compose up -d      # Grafana on the mapped port, dashboards auto-loaded
```

Docker here runs via **colima**, not Docker Desktop — `colima start` first, it does not survive a reboot.

## ⚠️ The dashboard files exist twice, and only one copy is live

```
provisioning/dashboards/json/*.json   ← THIS is what Grafana loads
dashboards/*.json                     ← an unused duplicate copy
```

`docker-compose.yml` mounts only `./provisioning` into the container, and
`provisioning/dashboards/victron.yml` points the file provider at
`/etc/grafana/provisioning/dashboards/json`. **Editing the top-level `dashboards/` directory changes
nothing at runtime.** The two copies are byte-identical today; any edit to the wrong one silently
desynchronises them. Edit `provisioning/dashboards/json/` and mirror to `dashboards/` only if you
want the duplicate kept in step.

Five dashboards: `victron-overview`, `victron-energy`, `victron-env`, `victron-sys`, `errors`.

`allowUiUpdates: true`, so edits made in the Grafana UI stick at runtime — but they live in
`./data` (gitignored volume) and are **lost on a container rebuild** unless you export the JSON back
into `provisioning/dashboards/json/`.

## Defaults are lab-grade — do not expose this to the internet as shipped

`docker-compose.yml` ships working defaults so `docker compose up -d` just works:

- `GRAFANA_PASSWORD` defaults to **`victron123`**
- `INFLUXDB_TOKEN` defaults to **`victron-lab-token`**
- `GF_AUTH_ANONYMOUS_ENABLED` defaults to **true** (Viewer role)
- `GF_PANELS_DISABLE_SANITIZE_HTML=true` — hardcoded, not overridable by env

That combination is anonymous read access with a known password and HTML sanitisation off. Fine on a
LAN for a training rig; override every one of them via `.env` before putting it anywhere reachable.
**This repository is public** — never commit a real token or password into `docker-compose.yml` or a
dashboard JSON.

## Conventions

- Change behaviour through `.env` (see `.env.example`), not by editing `docker-compose.yml` — the
  compose file's `${VAR:-default}` fallbacks are the documented interface.
- Datasource wiring lives in `provisioning/datasources/influxdb.yml`; it expects the InfluxDB org,
  bucket and token from the `victron-influxdb` repo to match.
- `./data` is the Grafana state volume and is not tracked. Treat it as disposable.
