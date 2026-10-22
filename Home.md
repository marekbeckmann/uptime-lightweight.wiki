# Welcome to the uptime-lightweight Wiki

> [!IMPORTANT]
> This wiki is _AI generated_, double-check any commands before running them. 


**uptime-lightweight** (`uptime-lightweight`) is a lightweight, single-binary, self-hosted Uptime & Protocol Monitoring platform inspired by tools like Uptime Kuma and Gatus. It combines high-performance concurrent Go probing with a sleek, dark-mode-first React 19 web dashboard and native [Homepage](https://gethomepage.dev) widget integration.

---

## 🌟 What It Is

`uptime-lightweight` is engineered specifically for homelabbers, system administrators, and DevOps engineers who want dependable uptime monitoring without heavy container runtimes or complex multi-container database stacks:

- **Single Static Binary**: The entire React frontend is embedded directly into the Go executable via `go:embed`. Zero runtime dependencies.
- **GitOps & Declarative YAML**: Configured entirely via declarative `.yml` files in `./config/`. No web-based attack surface, no web admin forms, and zero risk of configuration drift.
- **Lightweight Embedded SQLite**: Persistence is handled by an embedded SQLite engine configured with Write-Ahead Logging (`WAL`) mode, automatic retention pruning, and zero maintenance.
- **Multi-Protocol Monitoring**:
  - **ICMP Ping**: Raw ICMP sockets with automatic unprivileged UDP fallback.
  - **TCP**: 3-way handshake verification on arbitrary ports.
  - **DNS**: Query resolution across standard UDP, TCP, DNS-over-TLS (`DoT`), and DNS-over-HTTPS (`DoH` RFC 8484).
  - **HTTPS**: Status code matching (wildcards like `20X`, `30X`, or ranges like `200-204`) and automated TLS certificate expiration tracking.
- **Maintenance Windows**: One-off downtime windows and recurring 5-field Cron maintenance periods that mute alerts and visually notify users on the dashboard.
- **Deduplicated Alerting**: Smart state change webhooks for Discord (rich embeds) and Generic JSON endpoints.
- **Native Homepage Widget Support**: Built-in, token-authenticated REST API for [Homepage](https://gethomepage.dev) Custom API widgets.
- **Live Hot Reloading**: Edit any YAML configuration in `./config/` and `uptime-lightweight` reloads instantly in-memory without dropping probe intervals.

---

## 🚀 Quick Navigation

- [Installation](#-installation)
  - [Building from Source](#1-building-from-source)
  - [systemd Service Setup (Non-Docker)](#2-systemd-service-configuration-for-bare-metal--vms)
  - [Docker & Docker Compose Deployment](#3-how-to-run-using-docker)
- [Configuration](#-configuration)
  - [Directory Hierarchy](#directory-hierarchy)
  - [Global Configuration (`config.yml`)](#global-configuration-configyml)
  - [Modular vs Monolithic Files (`zone1.yml`, `zone2.yml`)](#modular-vs-monolithic-configuration)
  - [Endpoint Probe Types & Options](#endpoint-probe-types--parameters)
  - [Zones Definition](#zones-configuration-configzonesyml)
  - [Maintenance Windows](#maintenance-windows)
  - [Alerting & Webhooks](#alerting--webhooks-configalertingwebhooksyml)
  - [Configuration Validation & Hot Reload](#configuration-validation--hot-reloading)
- [Related Documentation: Homepage Integration](#-related-documentation-homepage-integration)

---

## 📦 Installation

`uptime-lightweight` can be deployed either directly on bare-metal / virtual machines as a system service or as a container via Docker.

---

### 1. Building from Source

#### Prerequisites
- **Go**: 1.22+ (Go 1.24 recommended)
- **Node.js**: 20+ (Node.js 22 LTS recommended) and **npm**
- **Git**

#### Build Commands

```bash
# 1. Clone repository
git clone https://github.com/marekbeckmann/uptime-lightweight.git
cd uptime-lightweight

# 2. Build React frontend bundle
cd web
npm ci
npm run build
cd ..

# 3. Build single Go binary (embeds frontend dist)
go build -ldflags="-s -w" -o uptime-lightweight ./cmd/uptime-lightweight
```

Verify that the build succeeded:
```bash
./uptime-lightweight --config --validate
```

---

### 2. systemd Service Configuration (For Bare-Metal / VMs)

For users who prefer **not** to run Docker, running `uptime-lightweight` under `systemd` offers exceptional efficiency (~15-30MB RAM footprint), instant startup, and native system logging.

#### Step 1: Create System User and Directories

```bash
# Create dedicated system user
sudo useradd -r -s /bin/false -d /opt/uptime-lightweight -M uptime-lightweight

# Create directories
sudo mkdir -p /opt/uptime-lightweight/bin
sudo mkdir -p /etc/uptime-lightweight
sudo mkdir -p /var/lib/uptime-lightweight

# Copy binary and configuration files
sudo cp ./uptime-lightweight /opt/uptime-lightweight/bin/
sudo cp -r ./config/* /etc/uptime-lightweight/

# Secure file permissions
sudo chown -R root:root /opt/uptime-lightweight
sudo chown -R root:uptime-lightweight /etc/uptime-lightweight
sudo chmod -R 750 /etc/uptime-lightweight
sudo chown -R uptime-lightweight:uptime-lightweight /var/lib/uptime-lightweight
sudo chmod 700 /var/lib/uptime-lightweight
```

#### Step 2: Linux ICMP Ping Capabilities (Non-Root)

To allow the unprivileged `uptime-lightweight` user to send ICMP Echo requests (ping), grant the `CAP_NET_RAW` capability.

> [!TIP]
> You can either use `AmbientCapabilities=CAP_NET_RAW` in the systemd service file (shown below) or set it on the binary directly:
> ```bash
> sudo setcap cap_net_raw+ep /opt/uptime-lightweight/bin/uptime-lightweight
> ```
> *Note: Even without `CAP_NET_RAW`, `uptime-lightweight` automatically falls back to unprivileged UDP ping.*

#### Step 3: Create `/etc/systemd/system/uptime-lightweight.service`

```ini
[Unit]
Description=uptime-lightweight - Lightweight Declarative Uptime Monitoring Platform
Documentation=https://github.com/marekbeckmann/uptime-lightweight/wiki
After=network.target network-online.target
Wants=network-online.target

[Service]
Type=simple
User=uptime-lightweight
Group=uptime-lightweight
WorkingDirectory=/var/lib/uptime-lightweight
ExecStart=/opt/uptime-lightweight/bin/uptime-lightweight serve \
  --config-dir /etc/uptime-lightweight \
  --data-dir /var/lib/uptime-lightweight \
  --bind 0.0.0.0 \
  --port 8080
Restart=always
RestartSec=5s

# Timezone environment variable
Environment=TZ=Europe/Berlin

# Process Hardening & Linux Capabilities for ICMP Ping
CapabilityBoundingSet=CAP_NET_RAW
AmbientCapabilities=CAP_NET_RAW
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectControlGroups=true
PrivateTmp=true
RestrictSUIDSGID=true

# Filesystem Sandboxing: Read-only config, read-write SQLite data directory
ReadOnlyPaths=/etc/uptime-lightweight
ReadWritePaths=/var/lib/uptime-lightweight

# Resource limits
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

#### Step 4: Enable and Start Service

```bash
# Reload systemd daemon
sudo systemctl daemon-reload

# Enable on boot and start immediately
sudo systemctl enable --now uptime-lightweight

# Verify status
sudo systemctl status uptime-lightweight

# Stream real-time logs
sudo journalctl -u uptime-lightweight -f
```

---

### 3. How to Run Using Docker

#### Option A: Docker Compose (Recommended)

Save the following `docker-compose.yml`:

```yaml
services:
  uptime-lightweight:
    build:
      context: .
      dockerfile: Dockerfile
    image: uptime-lightweight:latest
    container_name: uptime-lightweight
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./config:/app/config:ro    # Configuration directory (read-only)
      - ./data:/app/data           # SQLite database persistence
    environment:
      - TZ=Europe/Berlin          # Match your local timezone
    cap_add:
      - NET_RAW                   # Required for privileged ICMP ping
```

Run in the background:
```bash
docker compose up -d
```

#### Option B: Docker CLI

```bash
# Build local image
docker build -t uptime-lightweight:latest .

# Run container
docker run -d \
  --name uptime-lightweight \
  --restart unless-stopped \
  -p 8080:8080 \
  -v $(pwd)/config:/app/config:ro \
  -v $(pwd)/data:/app/data \
  -e TZ=Europe/Berlin \
  --cap-add NET_RAW \
  uptime-lightweight:latest
```

Open `http://localhost:8080` in your browser.

---

## ⚙️ Configuration

`uptime-lightweight` uses pure declarative YAML files. There are **zero web-based administration endpoints**. All configuration is maintained in files and hot-reloads automatically.

---

### Directory Hierarchy

```text
config/
├── config.yml                         # Global daemon settings and UI branding
├── zones/                             # Category groupings
│   ├── networking.yml
│   └── webservers.yml
├── endpoints/                         # Target hosts and probes
│   ├── zone1.yml                      # Modular endpoint list for zone 1
│   ├── zone2.yml                      # Modular endpoint list for zone 2
│   └── public.yml                     # Any additional YAML files
├── maintenance/                       # Maintenance windows
│   ├── firewall-upgrade.yml           # One-off maintenance
│   └── scheduled/                     # Recurring cron-based maintenance
│       └── database-backup.yml
└── alerting/                          # Alert notifications
    └── webhooks.yml                   # Webhook configurations (Discord, generic)
```

---

### Global Configuration (`config.yml`)

The root `config.yml` controls polling defaults, timezone normalization, data retention, and custom UI branding:

```yaml
# Polling defaults
interval: "60s"                        # Default probe interval (e.g. 10s, 30s, 1m, 5m)
timeout: "5s"                          # Default probe network timeout
retries: 3                             # Consecutive failures required before marking DOWN
timezone: "Europe/Berlin"              # Timezone used for maintenance calculations and UI display
history_retention_days: 30             # Retention period for probe samples in SQLite
selfhst_icon_cdn: "https://cdn.jsdelivr.net/gh/selfhst/icons/svg/{icon}.svg"

# Optional Zone Collapse Behavior
disableCollapse: false                 # If true, zones cannot be collapsed and remain permanently expanded
initiallyCollapsed: false              # If true, all zones start collapsed by default on fresh page load

# Optional Custom UI Branding
branding:
  title: "Status Dashboard"            # Main header title
  subtitle: "for my awesome homelab"   # Subtitle displayed below header
  footer: "© 2026 some-domain.org"     # Custom footer notice
  icon: "opnsense"                     # Header logo icon slug (from selfh.st/icons) or SVG URL
  favicon: ""                          # Browser favicon URL or icon slug
  tab_title: "Status Dashboard"        # Browser tab title (<title> tag)
```

#### Detailed Subcategories

| Field | Description |
| :--- | :--- |
| `interval` | Default polling interval applied to endpoints that do not define their own `interval`. Accepts duration strings like `15s`, `30s`, `1m`. |
| `timeout` | Connection/probe timeout. If a target does not reply within this window, the attempt fails. |
| `retries` | Number of sequential failed attempts before transitioning an endpoint's state to DOWN. |
| `timezone` | IANA timezone used for cron calculations and date formatting. |
| `history_retention_days` | Automatically purges historical probe results older than this many days from SQLite. |
| `selfhst_icon_cdn` | URL template for fetching SVG icons from [selfh.st/icons](https://selfh.st/icons). Use `{icon}` as the placeholder. |
| `disableCollapse` | (Default `false`). When `true`, zones cannot be collapsed and remain permanently expanded. (Supports `disableCollapse` or `disable_collapse`). |
| `initiallyCollapsed` | (Default `false`). When `true`, all zones render collapsed on initial page load. (Supports `initiallyCollapsed` or `initially_collapsed`). |
| `branding` | Customizes the dashboard header, title, subtitle, footer, tab title, and logo without rebuilding the frontend. Supports pre-defined dynamic variables such as `{current_year}`, `{current_date}`, `{current_time}`, `{timezone}`, `{version}`, `{hostname}`, `{total_endpoints}`, `{total_zones}`. |

---

### Modular vs Monolithic Configuration

`uptime-lightweight` gives you total flexibility in how you organize files inside `config/endpoints/` and `config/zones/`:

#### Modular Per-Zone YAML Files (Recommended)
You can create multiple `.yml` files inside `config/endpoints/` grouped by location, team, or zone for maximum clarity:

- `config/endpoints/zone1.yml`
- `config/endpoints/zone2.yml`
- `config/endpoints/external.yml`

Example `config/endpoints/zone1.yml`:
```yaml
- id: "core-router"
  display_name: "Core Gateway"
  zone: "networking"
  icon: "opnsense"
  type: "ping"
  target: "192.168.1.1"

- id: "switch-rack1"
  display_name: "10G Core Switch"
  zone: "networking"
  icon: "cisco"
  type: "ping"
  target: "192.168.1.2"
```

Example `config/endpoints/zone2.yml`:
```yaml
- id: "k8s-api"
  display_name: "Kubernetes Control Plane"
  zone: "compute"
  icon: "kubernetes"
  type: "tcp"
  target: "10.0.0.10"
  port: 6443

- id: "ceph-dashboard"
  display_name: "Ceph Storage Web"
  zone: "compute"
  icon: "ceph"
  type: "https"
  target: "https://ceph.lan:8443"
  ignore_tls_errors: true
```

#### Monolithic Single File
Alternatively, put all your hosts inside a single file such as `config/endpoints/endpoints.yml` or `config/endpoints/all.yml`.

#### Individual Per-Host Files
Or create one file per host (`config/endpoints/gateway.yml`, `config/endpoints/dns.yml`), ideal for automated GitOps pipelines.

---

### Endpoint Probe Types & Parameters

All endpoints support these common attributes:
- `id`: Unique identifier (string).
- `display_name`: Human-readable label (string).
- `zone`: Matching zone ID (string).
- `icon`: selfh.st/icons slug (string, e.g. `proxmox`, `cloudflare`, `traefik`).
- `show_target`: Whether to display the target IP/hostname on the UI card (boolean).
- `interval`: Optional override for polling frequency (e.g. `"30s"`).
- `timeout`: Optional override for network timeout (e.g. `"3s"`).
- `retries`: Optional override for retry count.

#### 1. `ping` (ICMP Echo)
```yaml
- id: "gateway-ping"
  display_name: "OPNsense Gateway"
  zone: "networking"
  icon: "opnsense"
  type: "ping"
  target: "1.1.1.1"
  interval: "30s"
  timeout: "3s"
  retries: 3
  show_target: false
```

#### 2. `tcp` (TCP 3-Way Handshake)
```yaml
- id: "dns-tcp"
  display_name: "Cloudflare DNS TCP"
  zone: "networking"
  icon: "cloudflare"
  type: "tcp"
  target: "1.1.1.1"
  port: 53
  interval: "30s"
  timeout: "3s"
  retries: 3
  show_target: false
```

#### 3. `dns` (Nameserver Resolution)
Supports standard UDP, TCP, DNS-over-TLS (`dot`), and DNS-over-HTTPS (`doh` RFC 8484):
```yaml
- id: "adguard-doh"
  display_name: "AdGuard DoH"
  zone: "networking"
  icon: "adguardhome"
  type: "dns"
  hostname: "cloudflare.com"
  server: "https://dns.adguard-dns.com/dns-query"
  protocol: "doh"                      # udp, tcp, dot, doh
  port: 443                            # 53, 853, or 443
  query_type: "A"                      # A, AAAA, CNAME, TXT, MX
  interval: "60s"
  timeout: "5s"
```

#### 4. `https` (HTTP/HTTPS Status & TLS Expiry)
```yaml
- id: "public-portal"
  display_name: "Cloudflare Web Portal"
  zone: "webserver"
  icon: "cloudflare"
  type: "https"
  target: "https://cloudflare.com"
  method: "GET"
  accepted_status_codes:
    - "20X"                            # 200, 201, 204
    - "30X"                            # 301, 302, 307
    - "200-204"                        # Numeric ranges
  ignore_tls_errors: false             # Set true for self-signed homelab certs
  tls_expiry_warn_days: [14, 7, 3]     # Send alert warnings at 14, 7, and 3 days before expiry
  interval: "60s"
  timeout: "5s"
  show_target: true
```

---

### Zones Configuration (`config/zones/*.yml`)

Zones visually group endpoints on the dashboard:

```yaml
- id: "networking"
  display_name: "Networking & DNS"
  description: "Core switches, routers, and firewalls"
  order: 1
  icon: "opnsense"

- id: "webserver"
  display_name: "Web Services & Apps"
  description: "Public facing portals and internal APIs"
  order: 2
  icon: "traefik"
```

---

### Maintenance Windows

During maintenance, alerts are muted and affected services display a maintenance indicator on the dashboard.

#### 1. One-Off Maintenance (`config/maintenance/<name>.yml`)
```yaml
id: "firewall-upgrade"
title: "Core Firewall Firmware Upgrade"
message: "Core firewall firmware update and reboot"
start_date: "2026-10-25"
start_time: "02:00"
end_date: "2026-10-25"
end_time: "04:00"
remindme: 2                            # Send webhook reminder 2 hours prior
affected_zones:
  - "networking"
affected_hosts:
  - "all"                              # Or specific IDs: ["gateway-ping"]
```

#### 2. Recurring Scheduled Maintenance (`config/maintenance/scheduled/<name>.yml`)
```yaml
id: "database-backup"
title: "Nightly Database Snapshot"
message: "Automated snapshot and WAL archiving"
schedule: "0 1 * * *"                  # Standard 5-field CRON (Daily at 01:00)
duration: "45m"
remindme: 1                            # Reminder 1 hour before
affected_zones:
  - "webserver"
affected_hosts:
  - "all"
```

---

### Alerting & Webhooks (`config/alerting/webhooks.yml`)

`uptime-lightweight` dispatches deduplicated event alerts to Discord rich embeds or generic JSON endpoints:

```yaml
webhooks:
  - id: "discord"
    type: "discord"
    url: "https://discord.com/api/webhooks/YOUR_WEBHOOK_URL"
    events:
      - "host_down"
      - "host_up"
      - "tls_expiry"
      - "maintenance_created"
      - "maintenance_reminder"

  - id: "generic-siem"
    type: "generic"
    url: "http://webhook.internal.lan/alerts"
    events:
      - "host_down"
      - "host_up"
```

---

### Configuration Validation & Hot Reloading

#### Validate Syntax Without Starting
```bash
uptime-lightweight --config --validate
```
```text
Validating configuration files in ./config...
✓ Global config: OK
✓ 2 zones defined: OK
✓ 4 endpoints defined: OK
✓ 1 one-off maintenance, 1 scheduled: OK
✓ 2 webhooks configured: OK
Configuration valid. 0 errors found.
```

#### Hot Reload
The daemon automatically watches `./config/`. When any file is created, modified, or deleted, `uptime-lightweight` reloads in-memory with **zero downtime and zero missed checks**.

---

## 🔗 Related Documentation: Homepage Integration

`uptime-lightweight` includes first-class integration with [Homepage](https://gethomepage.dev).

### 1. Generate an API Token

Generate a token using the CLI:
```bash
uptime-lightweight --api --token --new --name "Homelab Production"
```

The CLI prints your token credentials and a ready-to-paste snippet for Homepage:

```text
Generated API Token for Homepage Integration:
---------------------------------------------------------------
Token ID:     tok_4f8b9e1c2a
Token Secret: sec_8d7e6f5a4b3c2d1e
---------------------------------------------------------------
```

### 2. Add to Homepage `services.yaml`

Paste the snippet into your Homepage `services.yaml` configuration:

```yaml
- Uptime Monitor:
    icon: uptime-kuma.png
    href: http://localhost:8080/
    description: System Availability
    widget:
      type: customapi
      url: http://localhost:8080/api/v1/status/summary
      refreshInterval: 10000
      headers:
        X-API-Token-Id: tok_4f8b9e1c2a
        X-API-Token-Secret: sec_8d7e6f5a4b3c2d1e
      mappings:
        - field: "Hosts Up"
          label: "Up"
          format: number
        - field: "Hosts Down"
          label: "Down"
          format: number
        - field: "Uptime"
          label: "Uptime"
          format: percent
```

### 3. Token Management Commands

```bash
# List all generated tokens and their last used timestamp
uptime-lightweight --api --token --list

# Revoke a token immediately
uptime-lightweight --api --token --revoke <token_id>
```

---

## 📚 Detailed Wiki Pages

For in-depth guides and specific setups, consult the dedicated wiki sub-pages:
- [[Installation Guide|Installation]] - Source compilation details, systemd sandboxing, and Docker configurations.
- [[Configuration Reference|Configuration]] - In-depth breakdown of every YAML parameter and protocol check.
- [[Homepage Integration|Homepage-Integration]] - Setting up Homepage custom API widgets and token security.
