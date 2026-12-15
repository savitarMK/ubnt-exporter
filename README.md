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

- **Minimal Distroless Footprint:** Static Go binary (~10–15 MB RAM under load) packaged in a ~15 MB `gcr.io/distroless/static-debian13` image (`UID/GID 1000`).
- **Full Ubiquiti Generation & Port Support:** Modern TLS 1.2/1.3 + legacy AirOS v6 RSA/TLS 1.0+ cipher suites, global and per-device custom ports (`defaults.port` / `devices[].port`), and multi-radio NAT port-forwarding.
- **High-Concurrency Zero-Contention Engine:** Semaphore-bounded worker pool, `X-Auth-Token` session reuse, and atomic in-memory metric commits decoupled from `/metrics` reads.
- **Prometheus 3.x & OpenMetrics 2.0 Native:** 159 unified metrics, Hybrid Native Histograms, Unix Domain Sockets (`unix:///...`), and universal custom label propagation (`pop`, `tower`, `sector`, `area`) across all metrics for join-free Grafana filtering.
- **Zero-Downtime Reload (`SIGHUP`):** Hot-reload credentials, external `secrets.yaml`, custom ports, log levels, and labels via `ubnt-exporter reload` with automatic stale-series purging.
- **Enterprise Logging & Alerting:** Structured JSON, ArcSight CEF, RFC 5424, and BSD Syslog with log-storm dampening, plus turnkey Prometheus 3.x & Alertmanager 0.34+ templates.

---

## Quick Start

```bash
cp examples/config.yaml.example config.yaml
cp examples/system.yaml.example system.yaml
```

Run with **Docker Compose** (multi-arch `linux/amd64` & `linux/arm64` image; for Systemd, Kubernetes, or Unix sockets see [Production Deployment](docs/exporter.md#production-deployment)):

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

---

## Documentation & Configuration Templates

All guides ([`docs/`](docs/)) and ready-to-use templates ([`examples/`](examples/)) are organized in a single map:

| Topic | Documentation Guide | Turnkey Template / Assets |
| :--- | :--- | :--- |
| **Inventory, Custom Ports & Labels** | [Configuration Guide](docs/configuration.md#device-inventory-configyaml) | [`examples/config.yaml.example`](examples/config.yaml.example) |
| **External Secrets (`credentials_file`)** | [Secrets Management](docs/configuration.md#external-secrets-management) | [`examples/secrets.yaml.example`](examples/secrets.yaml.example) |
| **Server, Timeouts, `/probe` & Logging** | [Runtime Options](docs/configuration.md#server--runtime-options-systemyaml) | [`examples/system.yaml.example`](examples/system.yaml.example) |
| **Prometheus, Metrics & Alerting** | [Exporter & Alerting Guide](docs/exporter.md) | [`examples/alerts.yaml.example`](examples/alerts.yaml.example) · [`examples/alertmanager.yaml.example`](examples/alertmanager.yaml.example) |
| **CLI Diagnostics & Troubleshooting** | [Diagnostics Guide](docs/diagnostics.md) | [`testdata/fixtures/`](testdata/fixtures/) *(anonymized hardware captures)* |
| **Architecture & Contributions** | [Contributing Guide](CONTRIBUTING.md) | [`.github/SECURITY.md`](.github/SECURITY.md) *(Security Policy)* |

### `config.yaml` & AirOS Custom Port Alignment

In AirOS (**Services → Web Server**), **`SECURE SERVER PORT`** speaks **HTTPS (`ssl: true`)** while **`SERVER PORT`** speaks **plain HTTP (`ssl: false`)**. Connection settings (`port`, `ssl`, `username`, `password`, `enabled_collectors`) sit at the device root level (never inside `labels:`), and exported `ip` / `ap_ip` metric labels always remain pure IP addresses without `:port`:

```yaml
defaults:
  username: "monitoring_user"
  password: "SecureDevicePassword123"   # Or credentials_file: "secrets.yaml"
  ssl: true                             # Default HTTPS (:443 unless 'port' is set)
  # port: 8443                          # Optional fleet-wide custom port (1-65535)
  labels:
    region: "us-east"

devices:
  - name: "AP-SECTOR-01"                # Default HTTPS -> https://192.168.1.10/api/v1.0 (:443)
    ip: "192.168.1.10"
    labels:
      tower: "tower-north"

  - name: "AP-HARDENED-8443"            # Case 1 below -> https://192.168.1.20:8443/api/v1.0
    ip: "192.168.1.20"
    port: 8443

  - name: "AP-HTTPS-8080"               # Case 2 below -> https://192.168.1.21:8080/api/v1.0
    ip: "192.168.1.21"
    port: 8080

  - name: "AP-PLAIN-HTTP-8080"          # Case 3 below -> http://192.168.1.30:8080/api/v1.0
    ip: "192.168.1.30"
    ssl: false                          # Required when targeting AirOS plain-HTTP 'SERVER PORT'
    port: 8080
```

**Case 1 — Hardened Custom HTTPS (`8443`, recommended):** `SECURE SERVER PORT: 8443` with `ALLOW INSECURE PROTOCOLS: OFF` → `ssl: true`, `port: 8443`.

<p align="center">
  <img src="docs/images/airos-https-custom-port-8443.png" alt="AirOS Hardened HTTPS on Secure Server Port 8443" width="820" />
  <br />
  <sub><em>Encrypted HTTPS on <code>SECURE SERVER PORT: 8443</code> with plain-HTTP login disabled &rarr; <code>ssl: true</code>, <code>port: 8443</code>.</em></sub>
</p>

**Case 2 — Encrypted HTTPS on `8080`:** Keep `SERVER PORT` on `80` (AirOS requires distinct port numbers) and set `SECURE SERVER PORT: 8080` → `ssl: true`, `port: 8080`.

<p align="center">
  <img src="docs/images/airos-https-custom-port-8080.png" alt="AirOS Encrypted HTTPS on Secure Server Port 8080" width="820" />
  <br />
  <sub><em>Encrypted HTTPS on <code>SECURE SERVER PORT: 8080</code> (with <code>SERVER PORT: 80</code>) &rarr; <code>ssl: true</code>, <code>port: 8080</code>.</em></sub>
</p>

**Case 3 — Dual Custom Ports / Plain-HTTP `SERVER PORT` (`8080`):** Whenever `8080` is under plain-HTTP `SERVER PORT`, pair it with `ssl: false` (or target `8443` with `ssl: true`). For NAT port-forwarding and mixed inheritance rules, see [AirOS Ports & SSL Alignment](docs/configuration.md#airos-web-server-ports--ssl-alignment-port--ssl).

<p align="center">
  <img src="docs/images/airos-dual-custom-ports-8443-8080.png" alt="AirOS Dual Custom Ports 8443 HTTPS and 8080 HTTP" width="820" />
  <br />
  <sub><em>Dual custom ports: use <code>ssl: true, port: 8443</code> for HTTPS or <code>ssl: false, port: 8080</code> for plain HTTP.</em></sub>
</p>

---

## CLI & Testing

| Command | Description |
| :--- | :--- |
| `run` / `health` | Start the metrics daemon (`/metrics`, `/probe`, `/logs`, `/healthz`) or check container liveness. |
| `check` / `show` / `reload` | Validate YAML & label schemas, inspect masked active config, or trigger zero-downtime `SIGHUP` reloads. |
| `diag` / `inspect` / `export` | Render live RF link-quality tables, per-collector breakdowns, or dry-run Prometheus exposition previews. |
| `query` / `metrics` / `logs` | Filter live telemetry via RE2/presets (`signal`, `cpu`, `clients`, `rf`), search all 159 definitions, or tail logs. |
| `test` / `cli` | Run built-in verification suites (`metrics`, `collectors`, `connectivity`, `endpoint`) or open the interactive `ubnt-cli>` shell. |

```bash
# Validate configuration, hot-reload daemon, or test custom-port connectivity
docker exec ubnt-exporter ubnt-exporter check
docker exec ubnt-exporter ubnt-exporter reload
docker exec ubnt-exporter ubnt-exporter test connectivity -t 192.168.1.20:8443

# Live RF audit, semantic query, or offline fixture replay (no live hardware required)
docker exec ubnt-exporter ubnt-exporter diag -t "^AP.*"
ubnt-exporter diag -f testdata/fixtures/airmax_ac_ptmp.json

# Run full unit test suite with race detector (locally or in reproducible Go 1.27.5 container)
go test -v -race -coverpkg=./internal/...,./cli/... ./test/...
docker run --rm -v "$(pwd)":/app -w /app golang:1.27.5-bookworm go test -v -buildvcs=false ./test/...
```

---

## License

Licensed under the GNU General Public License v2.0 — see [LICENSE](LICENSE). For vulnerability reporting, see [Security Policy](.github/SECURITY.md).
