# ubnt-exporter

[![Release](https://img.shields.io/badge/version-v2.2.0-blue.svg)](VERSION)
[![Go Version](https://img.shields.io/badge/go-1.27.5-00ADD8.svg)](go.mod)
[![Docker Image](https://img.shields.io/badge/docker-distroless%2Fstatic--debian13-2496ED.svg)](Dockerfile)
[![Prometheus](https://img.shields.io/badge/prometheus-3.x%20ready-E6522C.svg)](https://prometheus.io)
[![License](https://img.shields.io/badge/license-GPL--2.0-green.svg)](LICENSE)

High-performance Prometheus 3.x and OpenMetrics 2.0 exporter for Ubiquiti **AirMAX AC (AirOS v8)**, **AirMAX M-Series (AirOS v6)**, **LTU**, and **AirFiber 5XHD** wireless infrastructure, written in Go.

```text
+-----------------------+           +-----------------------+           +-----------------------+
|  Prometheus Server    |  Scrape   |     ubnt-exporter     |   REST    | Ubiquiti Radios       |
|                       | --------> |                       | --------> |  - AirMAX AC / M      |
|  - /metrics (Daemon)  |           |  - Worker Pool        | HTTP/TLS  |  - AirFiber 5XHD      |
|  - /probe (On-demand) |           |  - Token Persistence  | Custom :P |  - LTU Series         |
+-----------------------+           +-----------------------+           +-----------------------+
```

### Key Capabilities

- **Minimal Distroless Footprint:** Static Go binary (~10–15 MB RAM under load) packaged in a ~15 MB `gcr.io/distroless/static-debian13` image running as `UID/GID 1000`.
- **Full Ubiquiti Generation & Port Support:** Modern TLS 1.2/1.3 + legacy AirOS v6 RSA/TLS 1.0+ cipher suites, global and per-device custom ports (`defaults.port` / `devices[].port`), and multi-radio NAT port-forwarding.
- **High-Concurrency Zero-Contention Engine:** Semaphore-bounded worker pool, `X-Auth-Token` session reuse, and atomic in-memory metric commits decoupled from `/metrics` reads.
- **Prometheus 3.x & OpenMetrics 2.0 Native:** 159 unified metric definitions, Hybrid Native Histograms, Unix Domain Socket (`unix:///...`) support, and universal custom label propagation (`pop`, `tower`, `sector`, `area`) across every metric for join-free Grafana filtering.
- **Zero-Downtime Operations (`SIGHUP`):** Hot-reload credentials, external `secrets.yaml`, custom ports, logging levels, and labels via `ubnt-exporter reload` with automatic stale-series purging.
- **Built-in CLI & Offline Fixture Replay:** Integrated `cli`, `check`, `diag`, `inspect`, `query` (RE2 presets), `logs`, `health`, and hardware-free `-f` JSON fixture replay.
- **Enterprise Logging & Turnkey Alerting:** Structured JSON, ArcSight CEF, RFC 5424, and BSD Syslog with log-storm dampening, plus ready-to-use Prometheus 3.x & Alertmanager 0.34+ templates.

---

## Quick Start

1. Copy the configuration templates from [`examples/`](examples/):

```bash
cp examples/config.yaml.example config.yaml
cp examples/system.yaml.example system.yaml
```

2. Run with **Docker Compose** (official multi-arch `linux/amd64` & `linux/arm64` image):

```yaml
services:
  ubnt-exporter:
    image: ghcr.io/savitarmk/ubnt-exporter:latest
    container_name: ubnt-exporter
    restart: unless-stopped
    ports:
      - "8000:8000"
    volumes:
      - ./config.yaml:/app/config.yaml:ro
      - ./system.yaml:/app/system.yaml:ro
    command: ["run"]
```

```bash
docker compose up -d
curl -s http://localhost:8000/metrics | grep ubnt_
```

> [!TIP]
> For standalone binary, `docker run`, Systemd, Unix Domain Sockets, or Kubernetes manifests, see [Production Deployment](docs/exporter.md#production-deployment).

---

## Configuration & Examples (`examples/`)

All turnkey configuration and alerting templates live in [`examples/`](examples/):

| Template | Purpose | Reference Guide |
| :--- | :--- | :--- |
| [`examples/config.yaml.example`](examples/config.yaml.example) | Radio inventory, global/per-device credentials, `ssl`, custom `port`, dimensional `labels`, and collector toggles. | [Device Inventory](docs/configuration.md#device-inventory-configyaml) |
| [`examples/system.yaml.example`](examples/system.yaml.example) | HTTP/Unix listeners, worker pool concurrency, timeouts, `/probe` CIDR allowlists, and SIEM logging formats. | [Server & Runtime](docs/configuration.md#server--runtime-options-systemyaml) |
| [`examples/secrets.yaml.example`](examples/secrets.yaml.example) | GitOps external credentials file (`credentials_file`) with global defaults and per-device (`name`, `ip:port`, `ip`) overrides. | [External Secrets](docs/configuration.md#external-secrets-management) |
| [`examples/alerts.yaml.example`](examples/alerts.yaml.example) | Prometheus 3.x alerting rules for RF degradation, chain imbalance, Ethernet negotiation, and daemon self-health. | [PromQL Alert Catalog](docs/exporter.md#production-promql-alert-catalog) |
| [`examples/alertmanager.yaml.example`](examples/alertmanager.yaml.example) | Alertmanager 0.34+ routing, AP/CPE hierarchical inhibition, Slack flapping mitigation, and Telegram HTML notifications. | [Alertmanager Integration](docs/exporter.md#alerting--alertmanager-integration) |

### Inventory Example (`config.yaml`)

```yaml
defaults:
  username: "monitoring_user"
  password: "SecureDevicePassword123"   # Or use credentials_file: "secrets.yaml"
  ssl: true                             # Default HTTPS (:443 unless 'port' is set)
  # port: 8443                          # Optional fleet-wide custom port (1-65535)
  labels:
    region: "us-east"

devices:
  - name: "AP-SECTOR-01"                # Inherits ssl: true -> https://192.168.1.10/api/v1.0 (:443)
    ip: "192.168.1.10"
    labels:
      tower: "tower-north"

  - name: "AP-BACKHAUL-8443"            # Custom HTTPS Secure Server Port -> https://192.168.1.20:8443/api/v1.0
    ip: "192.168.1.20"
    port: 8443
    enabled_collectors:
      peers: false

  - name: "AP-SECTOR-HTTP-8080"         # Custom plain-HTTP Server Port -> http://192.168.1.30:8080/api/v1.0
    ip: "192.168.1.30"
    ssl: false                          # Required when targeting AirOS plain-HTTP 'SERVER PORT'
    port: 8080
```

> [!IMPORTANT]
> Connection settings (`port`, `ssl`, `username`, `password`, `enabled_collectors`) must be indented at the device root level—never inside `labels:`. Exported Prometheus `ip` / `ap_ip` labels always remain pure IP addresses (`192.168.1.30`, without `:port`).

### AirOS Custom Ports & SSL Alignment

In AirOS (**Services → Web Server**), **`SECURE SERVER PORT`** speaks **HTTPS (`ssl: true`)** while **`SERVER PORT`** speaks **plain HTTP (`ssl: false`)**. Match your `config.yaml` to the target listener (full details and NAT port-forwarding examples in the [Configuration Guide](docs/configuration.md#airos-web-server-ports--ssl-alignment-port--ssl)):

#### 1. Hardened Custom HTTPS Port (`8443` — Recommended)

Set `SECURE SERVER PORT: 8443` with `ALLOW INSECURE PROTOCOLS: OFF`, and configure `ssl: true` + `port: 8443` in `config.yaml`:

<p align="center">
  <img src="docs/images/airos-https-custom-port-8443.png" alt="AirOS Hardened HTTPS on Secure Server Port 8443" width="820" />
  <br />
  <sub><em>Encrypted HTTPS on <code>SECURE SERVER PORT: 8443</code> with plain-HTTP login disabled &rarr; <code>ssl: true</code>, <code>port: 8443</code>.</em></sub>
</p>

#### 2. Encrypted HTTPS on Port `8080`

To run **HTTPS** specifically on `8080`, keep `SERVER PORT` on `80` (AirOS requires distinct port numbers) and set `SECURE SERVER PORT: 8080` → `ssl: true`, `port: 8080`:

<p align="center">
  <img src="docs/images/airos-https-custom-port-8080.png" alt="AirOS Encrypted HTTPS on Secure Server Port 8080" width="820" />
  <br />
  <sub><em>Encrypted HTTPS on <code>SECURE SERVER PORT: 8080</code> (with <code>SERVER PORT: 80</code>) &rarr; <code>ssl: true</code>, <code>port: 8080</code>.</em></sub>
</p>

#### 3. Dual Custom Ports / Plain-HTTP `SERVER PORT` (`8080`)

When `8080` is configured under plain-HTTP **`SERVER PORT`**, always pair `port: 8080` with **`ssl: false`** (or target `SECURE SERVER PORT: 8443` with `ssl: true`, `port: 8443`):

<p align="center">
  <img src="docs/images/airos-dual-custom-ports-8443-8080.png" alt="AirOS Dual Custom Ports 8443 HTTPS and 8080 HTTP" width="820" />
  <br />
  <sub><em>Dual custom ports: use <code>ssl: true, port: 8443</code> for HTTPS or <code>ssl: false, port: 8080</code> for plain HTTP.</em></sub>
</p>

---

## CLI & Diagnostics Quick Reference

The binary includes a full diagnostic and administration suite usable on the host or inside the distroless container (full manual in [`docs/diagnostics.md`](docs/diagnostics.md)):

| Command | Description |
| :--- | :--- |
| `run` / `health` | Start the metrics daemon (`/metrics`, `/probe`, `/logs`, `/healthz`) or run container liveness checks. |
| `check` / `show` / `reload` | Validate YAML & label schemas, inspect masked active config, or trigger zero-downtime `SIGHUP` reloads. |
| `diag` / `inspect` / `export` | Render live RF link-quality tables, per-collector breakdowns, or dry-run Prometheus exposition previews. |
| `query` / `metrics` / `logs` | Filter live telemetry via RE2/presets (`signal`, `cpu`, `clients`, `rf`), search all 159 definitions, or tail logs. |
| `test` / `cli` | Run built-in verification suites (`metrics`, `collectors`, `connectivity`, `endpoint`) or open the interactive `ubnt-cli>` shell. |

```bash
# Validate configuration and reload the running container without downtime
docker exec ubnt-exporter ubnt-exporter check
docker exec ubnt-exporter ubnt-exporter reload

# Verify TCP, TLS certificate, login token, and collectors on a custom-port radio
docker exec ubnt-exporter ubnt-exporter test connectivity -t 192.168.1.20:8443

# Interactive RF link-quality audit or semantic query
docker exec ubnt-exporter ubnt-exporter diag -t "^AP.*"
docker exec ubnt-exporter ubnt-exporter query signal -t AP-SECTOR-01

# Hardware-free offline replay using sanitized device captures
ubnt-exporter diag -f testdata/fixtures/airmax_ac_ptmp.json
```

---

## Documentation & Testing

- [**Configuration Guide (`docs/configuration.md`)**](docs/configuration.md) — Dual-file configuration, search hierarchy (`--cfg-dir`), AirOS port/SSL scenarios, `secrets.yaml`, `/probe` CIDR allowlists, and `SIGHUP` lifecycle.
- [**Prometheus & Exporter Guide (`docs/exporter.md`)**](docs/exporter.md) — Daemon vs. `/probe` scraping, OpenMetrics 2.0 & Native Histograms, full catalog of 159 Ubiquiti metrics + self-telemetry, PromQL alerts, and deployment manifests.
- [**Diagnostics & Troubleshooting (`docs/diagnostics.md`)**](docs/diagnostics.md) — CLI commands, RE2 query presets, structured logging formats (JSON, CEF, RFC 5424), dampening, and AirOS troubleshooting.
- [**Contributing & Offline Fixtures (`CONTRIBUTING.md`)**](CONTRIBUTING.md) — Architecture standards, Prometheus naming rules, and anonymized captures in [`testdata/fixtures/`](testdata/fixtures/).

```bash
# Run unit tests with race detector and coverage
go test -v -race -coverpkg=./internal/...,./cli/... ./test/...

# Reproducible containerized test run
docker run --rm -v "$(pwd)":/app -w /app golang:1.27.5-bookworm go test -v -buildvcs=false ./test/...
```

---

## Security & License

- **Security:** Please report vulnerabilities privately via GitHub Private Vulnerability Reporting as documented in the [Security Policy](.github/SECURITY.md).
- **License:** Licensed under the GNU General Public License v2.0 — see [LICENSE](LICENSE).
