# Homepage Dashboard Integration

`uptime-mon` provides native support for [Homepage](https://gethomepage.dev) via a high-performance **Custom API Widget** endpoint (`/api/v1/status/summary`).

This integration is secured with a dual-header token scheme (`X-API-Token-Id` and `X-API-Token-Secret`). Secret tokens are hashed using **SHA-256** prior to storage in the SQLite database, ensuring credentials are never exposed in plaintext.

---

## Generating an API Token

Use the `uptime-mon` CLI to generate a dedicated token. The CLI automatically outputs a complete, ready-to-paste `services.yaml` snippet for Homepage:

```bash
uptime-mon --api --token --new --name "Homelab Dashboard"
```

### Output Example

```text
Generated API Token for Homepage Integration:
---------------------------------------------------------------
Token ID:     tok_a1b2c3d4e5f6
Token Secret: sec_9z8y7x6w5v4u3t2s1r0q
---------------------------------------------------------------
```

---

## Homepage `services.yaml` Configuration

Add the following block to your Homepage `services.yaml` file (replacing the URL and token credentials with your actual server address and generated keys):

```yaml
- Infrastructure:
    - Uptime Monitor:
        icon: uptime-kuma.png
        href: http://uptime.lan:8080/
        description: System Availability & Infrastructure Health
        widget:
          type: customapi
          url: http://uptime.lan:8080/api/v1/status/summary
          refreshInterval: 10000        # Refresh every 10 seconds
          headers:
            X-API-Token-Id: tok_a1b2c3d4e5f6
            X-API-Token-Secret: sec_9z8y7x6w5v4u3t2s1r0q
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

---

## API Summary Payload Format

When Homepage polls `GET /api/v1/status/summary`, `uptime-mon` responds with an authenticated JSON payload formatted for widget consumption:

```json
{
  "hosts_total": 12,
  "hosts_up": 11,
  "hosts_down": 1,
  "hosts_maintenance": 0,
  "uptime_percent": 91.67,
  "timestamp": "2026-10-21T19:30:00Z"
}
```

---

## Token Management CLI

You can list or revoke tokens at any time using the `uptime-mon` CLI:

### List Active Tokens
```bash
uptime-mon --api --token --list
```

```text
TOKEN ID             LABEL                CREATED AT             LAST USED AT           STATUS    
tok_a1b2c3d4e5f6     Homelab Dashboard    2026-10-21 18:30:00    2026-10-21 19:35:12    ACTIVE    
tok_f9e8d7c6b5a4     Staging Widget       2026-10-20 12:00:00    Never                  ACTIVE    
```

### Revoke a Token
Revoking a token immediately invalidates access from that widget without restarting the daemon:

```bash
uptime-mon --api --token --revoke tok_f9e8d7c6b5a4
```

```text
Token tok_f9e8d7c6b5a4 successfully revoked.
```
