# Installation Guide

`uptime-mon` is distributed as a single static executable that embeds all React frontend assets. It requires no external runtime dependencies other than a standard Linux/macOS environment (and optionally Docker).

---

## 1. Building from Source

### Prerequisites

Ensure you have the following installed on your build machine:
- **Go** 1.22+ (Go 1.24 recommended)
- **Node.js** 20+ (Node.js 22 LTS recommended) and **npm**
- **Git**

### Step-by-Step Build

1. **Clone the repository:**
   ```bash
   git clone https://github.com/marekbeckmann/uptime-lightweight.git
   cd uptime-lightweight
   ```

2. **Build the Frontend Assets:**
   The frontend is built using Vite, React 19, TypeScript, and Tailwind CSS.
   ```bash
   cd web
   npm ci
   npm run build
   cd ..
   ```
   *This compiles the single-page application into `web/dist/`, which is embedded into the binary during Go compilation.*

3. **Compile the Go Binary:**
   Compile a self-contained, stripped binary:
   ```bash
   go build -ldflags="-s -w" -o uptime-mon ./cmd/uptime-mon
   ```

4. **Verify the Binary:**
   ```bash
   ./uptime-mon --config --validate
   ```

---

## 2. systemd Service Setup (Non-Docker)

For bare-metal servers, virtual machines, or minimal Linux installations where Docker is undesirable, running `uptime-mon` as a hardened `systemd` service provides maximum reliability, low memory footprint (~15-30MB), and automatic restarts.

### 2.1. Create System User and Directory Layout

Create an isolated, unprivileged system user and configure dedicated directories for binaries, configuration files, and SQLite databases:

```bash
# 1. Create system user and group
sudo useradd -r -s /bin/false -d /opt/uptime-mon -M uptime-mon

# 2. Create directory structure
sudo mkdir -p /opt/uptime-mon/bin
sudo mkdir -p /etc/uptime-mon
sudo mkdir -p /var/lib/uptime-mon

# 3. Copy binary and configuration files
sudo cp ./uptime-mon /opt/uptime-mon/bin/
sudo cp -r ./config/* /etc/uptime-mon/

# 4. Set directory permissions
sudo chown -R root:root /opt/uptime-mon
sudo chown -R root:uptime-mon /etc/uptime-mon
sudo chmod -R 750 /etc/uptime-mon
sudo chown -R uptime-mon:uptime-mon /var/lib/uptime-mon
sudo chmod 700 /var/lib/uptime-mon
```

### 2.2. Linux Capabilities for ICMP Ping (Non-Root)

Raw ICMP sockets require the `CAP_NET_RAW` capability on Linux when executing without root privileges. You have two options:

**Option A (Recommended): Grant Ambient Capabilities in systemd**
The systemd unit file below includes `AmbientCapabilities=CAP_NET_RAW`, which grants raw network socket access to the process automatically without setting file caps.

**Option B: Grant binary file capability directly**
```bash
sudo setcap cap_net_raw+ep /opt/uptime-mon/bin/uptime-mon
```

> [!NOTE]
> Even if `CAP_NET_RAW` is not available, `uptime-mon` automatically falls back to unprivileged UDP ping mode (`ip4:udp`).

### 2.3. Create systemd Unit File

Create `/etc/systemd/system/uptime-mon.service`:

```ini
[Unit]
Description=uptime-mon - Lightweight Declarative Uptime Monitoring Platform
Documentation=https://github.com/marekbeckmann/uptime-lightweight/wiki
After=network.target network-online.target
Wants=network-online.target

[Service]
Type=simple
User=uptime-mon
Group=uptime-mon
WorkingDirectory=/var/lib/uptime-mon
ExecStart=/opt/uptime-mon/bin/uptime-mon serve \
  --config-dir /etc/uptime-mon \
  --data-dir /var/lib/uptime-mon \
  --bind 0.0.0.0 \
  --port 8080
Restart=always
RestartSec=5s

# Process Environment
Environment=TZ=Europe/Berlin

# Security Hardening & Isolation
CapabilityBoundingSet=CAP_NET_RAW
AmbientCapabilities=CAP_NET_RAW
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectControlGroups=true
PrivateTmp=true
RestrictSUIDSGID=true

# Read-only configuration, read-write SQLite data
ReadOnlyPaths=/etc/uptime-mon
ReadWritePaths=/var/lib/uptime-mon

# Resource limits
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

### 2.4. Enable and Start the Service

```bash
# Reload systemd manager configuration
sudo systemctl daemon-reload

# Enable service at system startup and start immediately
sudo systemctl enable --now uptime-mon

# Check operational status and live logs
sudo systemctl status uptime-mon
sudo journalctl -u uptime-mon -f
```

---

## 3. Docker Deployment

Deploying with Docker or Docker Compose is ideal for containerized homelabs and Kubernetes clusters.

### 3.1. Using Docker CLI

```bash
# Build the container image locally
docker build -t uptime-mon:latest .

# Run the container
docker run -d \
  --name uptime-mon \
  --restart unless-stopped \
  -p 8080:8080 \
  -v $(pwd)/config:/app/config:ro \
  -v $(pwd)/data:/app/data \
  -e TZ=Europe/Berlin \
  --cap-add NET_RAW \
  uptime-mon:latest
```

### 3.2. Using Docker Compose

Create or use the included `docker-compose.yml`:

```yaml
services:
  uptime-mon:
    build:
      context: .
      dockerfile: Dockerfile
    image: uptime-mon:latest
    container_name: uptime-mon
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./config:/app/config:ro    # Configuration directory (read-only for security)
      - ./data:/app/data           # SQLite database persistence
    environment:
      - TZ=Europe/Berlin          # Timezone for maintenance windows and timestamps
    cap_add:
      - NET_RAW                   # Allows ICMP ping without root
```

Run in background:
```bash
docker compose up -d
```

View container logs:
```bash
docker compose logs -f
```

---

## 4. CLI Reference

The `uptime-mon` binary includes built-in operational subcommands:

```bash
# Start the monitoring server (default)
uptime-mon serve [--port 8080] [--bind 0.0.0.0] [--config-dir ./config] [--data-dir ./data]

# Validate all YAML configuration files without starting daemon
uptime-mon --config --validate [--config-dir ./config]

# Generate a new API token for Homepage widget integration
uptime-mon --api --token --new [--name "My Dashboard"]

# List registered API tokens
uptime-mon --api --token --list

# Revoke an API token immediately
uptime-mon --api --token --revoke <token_id>
```
