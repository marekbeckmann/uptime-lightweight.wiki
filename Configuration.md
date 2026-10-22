# Configuration Reference

`uptime-mon` follows a strictly declarative **GitOps** configuration approach. All configuration resides inside a central directory (`./config/` by default, or configurable via `--config-dir`). There are **zero web-based administration endpoints**, preventing web-layer configuration tampering and eliminating state synchronization bugs.

---

## Directory Structure

A complete configuration layout looks like this:

```text
config/
├── config.yml                         # Global daemon settings and UI branding
├── zones/                             # Category groupings
│   ├── networking.yml
│   └── webservers.yml
├── endpoints/                         # Target hosts and probes
│   ├── zone1.yml                      # Modular endpoint list for zone 1
│   ├── zone2.yml                      # Modular endpoint list for zone 2
│   └── public-services.yml
├── maintenance/                       # Maintenance windows
│   ├── scheduled/                     # Recurring cron-based maintenance
│   │   └── database-backup.yml
│   └── firewall-upgrade.yml           # One-off scheduled maintenance
└── alerting/                          # Alert notifications
    └── webhooks.yml                   # Webhook configurations (Discord, generic)
```

---

## Global Configuration (`config.yml`)

The root `config.yml` controls polling defaults, timezone normalization, data retention, and custom UI branding:

```yaml
# Global defaults applied to endpoints that do not specify their own
interval: "60s"                        # Default probe interval (e.g. 10s, 30s, 1m, 5m)
timeout: "5s"                          # Default probe network timeout
retries: 3                             # Consecutive failures required before marking DOWN
timezone: "Europe/Berlin"              # Timezone used for maintenance calculations and UI display
history_retention_days: 30             # Retention period for probe samples in SQLite
selfhst_icon_cdn: "https://cdn.jsdelivr.net/gh/selfhst/icons/svg/{icon}.svg" # Icon CDN template

# Optional Custom UI Branding
branding:
  title: "Status Dashboard"            # Main header title
  subtitle: "Production Infrastructure" # Subtitle displayed below header
  footer: "© 2026 Homelab Operations"  # Footer text displayed at the bottom of the page
  icon: "opnsense"                     # Dashboard logo icon slug (from selfh.st/icons) or SVG
  favicon: "https://example.com/icon.png" # Browser favicon URL (or icon slug)
  tab_title: "Homelab | Live Status"   # Browser tab title (<title> tag)

# Optional Zone Collapse Behavior
disableCollapse: false                 # If true, zones cannot be collapsed and remain permanently expanded
initiallyCollapsed: false              # If true, all zones start collapsed by default on fresh page load
```

### Field Reference

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `interval` | duration | `"60s"` | Default probing frequency. Supports strings like `15s`, `1m`, `5m`. |
| `timeout` | duration | `"5s"` | Probe connection/handshake timeout before failing a check. |
| `retries` | integer | `3` | Number of sequential retries before transitioning status from UP to DOWN. |
| `timezone` | string | `"Europe/Berlin"` | IANA Timezone name (e.g. `UTC`, `America/New_York`, `Europe/Berlin`). |
| `history_retention_days`| integer | `30` | Number of days of historical latency/status metrics retained in SQLite. |
| `selfhst_icon_cdn` | string | CDN URL template | Pattern for resolving icon names using [selfh.st/icons](https://selfh.st/icons). |
| `disableCollapse` | boolean | `false` | If `true`, disables interactive zone collapsing so all zones remain permanently expanded. Supported as `disableCollapse` or `disable_collapse`. |
| `initiallyCollapsed` | boolean | `false` | If `true`, zones default to collapsed on initial page load (unless overridden by `disableCollapse` or user interaction). Supported as `initiallyCollapsed` or `initially_collapsed`. |
| `branding.title` | string | `"uptime-mon"` | Custom title displayed in the top navigation bar. Supports dynamic variables. |
| `branding.subtitle` | string | *default tagline* | Custom subtitle beneath title. Supports dynamic variables. |
| `branding.footer` | string | *default tagline* | Custom copyright/footer message. Supports dynamic variables. |
| `branding.icon` | string | `""` | selfh.st icon slug or custom URL for the dashboard header logo. |
| `branding.favicon` | string | `""` | Custom URL or selfh.st slug for browser favicon. |
| `branding.tab_title` | string | `"<Title> \| Status Dashboard"` | Custom text for browser window tab. Supports dynamic variables. |

---

### Dynamic Pre-Defined Variables in Branding

All text fields in `branding` (`title`, `subtitle`, `footer`, `tab_title`) support dynamic pre-defined template variables. These are evaluated dynamically on each dashboard request without requiring daemon restarts:

| Variable | Description | Example Output |
| :--- | :--- | :--- |
| `{current_year}` | 4-digit current year in configured timezone | `2026` |
| `{current_month}` | 2-digit current month in configured timezone | `10` |
| `{current_date}` | Current ISO date (`YYYY-MM-DD`) in configured timezone | `2026-10-22` |
| `{current_time}` | Current 24h time (`HH:MM`) in configured timezone | `17:30` |
| `{timezone}` | Configured timezone name | `Europe/Berlin` |
| `{version}` | Application daemon version | `1.0.0` |
| `{hostname}` | Machine operating system hostname | `homelab-srv-01` |
| `{total_endpoints}` | Total count of configured endpoints | `14` |
| `{total_hosts}` | Alias for `{total_endpoints}` | `14` |
| `{total_zones}` | Total count of configured zones | `3` |

#### Example Usage in `config.yml`

```yaml
branding:
  title: "Homelab ({total_endpoints} Monitors)"
  subtitle: "Monitoring services across {total_zones} zones on {hostname}"
  footer: "© {current_year} My Org • Running v{version} ({timezone})"
  tab_title: "Homelab ({current_year}) | Status"
```

> [!NOTE]
> Unrecognized tokens (e.g. `{custom_tag}`) or literal brackets are safely preserved verbatim without errors or crashes.

---

---

## Modular vs. Monolithic Configuration

You have complete architectural freedom in how you organize files inside `config/endpoints/` and `config/zones/`:

### Option A: Modular Per-Zone Files (Recommended for Clarity)
Organize your monitored hosts by zone, team, or location into multiple `.yml` files inside `config/endpoints/`:

- `config/endpoints/zone1.yml` (e.g. all networking hardware in rack 1)
- `config/endpoints/zone2.yml` (e.g. internal Kubernetes cluster services)
- `config/endpoints/dmz.yml`   (e.g. public reverse proxies and mail servers)

Example `config/endpoints/zone1.yml`:
```yaml
- id: "core-switch"
  display_name: "Core Switch 10G"
  zone: "networking"
  icon: "cisco"
  type: "ping"
  target: "10.0.0.2"

- id: "pfsense-gw"
  display_name: "pfSense Firewall"
  zone: "networking"
  icon: "pfsense"
  type: "tcp"
  target: "10.0.0.1"
  port: 443
```

### Option B: Monolithic Single File
Put all endpoints into a single file, such as `config/endpoints/endpoints.yml` or `config/endpoints/all.yml`:

```yaml
- id: "gateway-ping"
  display_name: "Gateway"
  zone: "networking"
  type: "ping"
  target: "1.1.1.1"

- id: "web-portal"
  display_name: "Web Portal"
  zone: "webservers"
  type: "https"
  target: "https://example.com"
```

### Option C: Dedicated File Per Endpoint
For GitOps setups with automated deployment pipelines (e.g. Ansible or Terraform generating files per VM):

- `config/endpoints/gateway-ping.yml`
- `config/endpoints/web-portal.yml`

*The loader automatically reads all `.yml` and `.yaml` files in `config/endpoints/`, recursively aggregating list entries or single-object definitions into the active runtime config.*

---

## Zones Configuration (`config/zones/*.yml`)

Zones group endpoints logically on the dashboard. They can be defined as single files or lists:

```yaml
# config/zones/zones.yml
- id: "networking"
  display_name: "Networking & DNS"
  description: "Core switches, routers, and nameservers"
  order: 1
  icon: "opnsense"

- id: "webserver"
  display_name: "Web Applications"
  description: "User portals and external HTTP services"
  order: 2
  icon: "traefik"
```

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | Yes | Unique identifier matched by endpoints (`zone: <id>`). |
| `display_name` | string | Yes | Display title in dashboard section headers. |
| `description` | string | No | Optional subtitle explaining the zone's scope. |
| `order` | integer | No | Integer determining display ordering on the dashboard (lowest first). |
| `icon` | string | No | Icon slug from selfh.st/icons. |

---

## Endpoint Probe Types & Parameters

Endpoints support 4 core protocol probes: **`ping`**, **`tcp`**, **`dns`**, and **`https`**.

### Common Endpoint Fields

All endpoints accept these base options:

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | Yes | Unique alphanumeric identifier. |
| `display_name` | string | Yes | Human-readable name displayed on dashboard. |
| `zone` | string | Yes | Zone ID to assign this endpoint under. |
| `icon` | string | No | selfh.st/icons slug (e.g. `proxmox`, `cloudflare`, `docker`). |
| `type` | string | Yes | Probe protocol: `ping`, `tcp`, `dns`, or `https`. |
| `show_target` | boolean| No | If `true`, the target host/URL is visible on the UI card. Default: `false`. |
| `interval` | duration| No | Overrides global `interval` (e.g. `"15s"`, `"2m"`). |
| `timeout` | duration| No | Overrides global `timeout` (e.g. `"2s"`). |
| `retries` | integer | No | Overrides global `retries` count. |

---

### 1. ICMP Ping Probe (`type: "ping"`)

Sends ICMP Echo Requests (falling back to unprivileged UDP ping if raw socket access is unavailable).

```yaml
- id: "core-router"
  display_name: "Core Gateway Router"
  zone: "networking"
  icon: "opnsense"
  type: "ping"
  target: "192.168.1.1"               # IPv4, IPv6, or hostname
  interval: "15s"
  timeout: "2s"
  retries: 2
  show_target: true
```

---

### 2. TCP Handshake Probe (`type: "tcp"`)

Performs a full TCP 3-way handshake (`SYN` -> `SYN-ACK` -> `ACK`) to verify port accessibility and service daemon health.

```yaml
- id: "database-port"
  display_name: "Production PostgreSQL"
  zone: "databases"
  icon: "postgresql"
  type: "tcp"
  target: "db.lan"
  port: 5432                           # Required TCP port number
  interval: "30s"
  timeout: "3s"
```

---

### 3. DNS Resolution Probe (`type: "dns"`)

Resolves DNS records against a specified nameserver using standard UDP, TCP, DNS-over-TLS (DoT), or DNS-over-HTTPS (DoH RFC 8484).

```yaml
- id: "adguard-doh"
  display_name: "AdGuard DNS (DoH)"
  zone: "networking"
  icon: "adguardhome"
  type: "dns"
  hostname: "cloudflare.com"           # Domain query payload
  server: "https://dns.adguard-dns.com/dns-query" # Nameserver IP/URL
  protocol: "doh"                      # Options: udp, tcp, dot, doh
  port: 443                            # Defaults: 53 (udp/tcp), 853 (dot), 443 (doh)
  query_type: "A"                      # Supported: A, AAAA, CNAME, TXT, MX
  interval: "60s"
  timeout: "5s"
```

---

### 4. HTTPS Probe (`type: "https"`)

Sends HTTP/HTTPS requests with configurable methods, wildcard HTTP status code matching, TLS verification options, and automated TLS certificate expiration tracking.

```yaml
- id: "main-portal"
  display_name: "Customer Web Portal"
  zone: "webservers"
  icon: "traefik"
  type: "https"
  target: "https://portal.example.com/healthz"
  method: "GET"                        # GET, POST, HEAD, PUT, etc. (Default: GET)
  accepted_status_codes:               # Wildcard matching and ranges supported
    - "20X"                            # Matches 200, 201, 204, etc.
    - "30X"                            # Matches redirects 301, 302, 307
    - "200-204"                        # Numeric ranges
    - "401"                            # Specific status codes
  ignore_tls_errors: false             # Set true to bypass self-signed certificate errors
  tls_expiry_warn_days: [14, 7, 3]     # Triggers warning alerts at 14, 7, and 3 days before expiry
  interval: "60s"
  timeout: "5s"
  show_target: true
```

---

## Maintenance Windows

Maintenance periods automatically silence alerting webhooks and visually highlight affected services on the dashboard.

### 1. One-Off Maintenance (`config/maintenance/<name>.yml`)

Used for planned, non-recurring downtime (e.g. firmware upgrades or hardware maintenance):

```yaml
id: "switch-upgrade"
title: "Core Switch Firmware 10.4 Upgrade"
message: "Upgrading core switch firmware; brief packet loss expected."
start_date: "2026-11-05"
start_time: "02:00"
end_date: "2026-11-05"
end_time: "04:30"
remindme: 2                            # Hours prior to window start to send notification
affected_zones:
  - "networking"
affected_hosts:
  - "all"                              # Or specific IDs: ["core-switch", "gateway-ping"]
```

### 2. Scheduled Recurring Maintenance (`config/maintenance/scheduled/<name>.yml`)

Used for periodic automated maintenance (e.g. backup snapshots, batch reboots):

```yaml
id: "weekly-backup"
title: "Sunday VM Snapshot & Backup"
message: "Automated snapshot backup and volume consolidation."
schedule: "0 3 * * 0"                  # Standard 5-field CRON (Every Sunday at 03:00)
duration: "90m"                        # Duration window (e.g. 45m, 2h)
remindme: 1                            # Send webhook reminder 1 hour before
affected_zones:
  - "webservers"
affected_hosts:
  - "all"
```

---

## Alerting & Webhooks (`config/alerting/webhooks.yml`)

`uptime-mon` includes built-in alert deduplication and state change notifications. Alerts are dispatched to Discord channels via rich embeds or to generic JSON webhooks (e.g. for SIEM, Grafana, n8n, or Home Assistant).

```yaml
webhooks:
  - id: "discord-ops"
    type: "discord"                    # Rich Discord embed with status coloring
    url: "https://discord.com/api/webhooks/YOUR_WEBHOOK_URL"
    events:
      - "host_down"                    # Fired when host goes DOWN
      - "host_up"                      # Fired when host recovers UP
      - "tls_expiry"                   # Fired when TLS certificate reaches threshold
      - "maintenance_created"          # Fired when a new maintenance window is scheduled
      - "maintenance_reminder"         # Fired N hours before maintenance starts

  - id: "generic-siem"
    type: "generic"                    # Standard JSON payload POST request
    url: "https://webhook.internal.lan/alerts"
    events:
      - "host_down"
      - "host_up"
```

---

## Hot Reload & Configuration Validation

### Validating Configuration
You can validate syntax, file references, zone mappings, and cron expressions without starting the service:

```bash
uptime-mon --config --validate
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

### Live Reloading
When running as a daemon, `uptime-mon` automatically watches `./config/` for file changes (`Create`, `Write`, `Remove`, `Rename`). Any valid update triggers an in-memory hot reload **with zero dropped probes and zero downtime**.
