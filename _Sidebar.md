# 📖 uptime-mon Wiki Navigation

- [[Home]]
- [[Installation Guide|Installation]]
  - [Build from Source](Installation#1-building-from-source)
  - [systemd Service](Installation#2-systemd-service-setup-non-docker)
  - [Docker & Compose](Installation#3-docker-deployment)
- [[Configuration Reference|Configuration]]
  - [Directory Hierarchy](Configuration#directory-structure)
  - [Global Config (config.yml)](Configuration#global-configuration-configyml)
  - [Modular vs Monolithic YAML](Configuration#modular-vs-monolithic-configuration)
  - [Probe Protocols](Configuration#endpoint-probe-types--parameters)
  - [Maintenance Windows](Configuration#maintenance-windows)
  - [Alerting & Webhooks](Configuration#alerting--webhooks)
- [[Homepage Integration|Homepage-Integration]]
  - [Generating API Tokens](Homepage-Integration#generating-an-api-token)
  - [Homepage services.yaml](Homepage-Integration#homepage-servicesyaml-configuration)
  - [Token Lifecycle](Homepage-Integration#token-management-cli)

---

> [!TIP]
> Changes to `./config/` are automatically hot-reloaded without restarting the daemon.
