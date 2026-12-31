---
description: Catalogue of the self-hosted services running in the homelab, with role, platform and current state.
---

# Services

The homelab runs a collection of self-hosted services for network infrastructure, monitoring, support, dashboards, automation and media.

| Service | Role | Platform | Current state |
|---|---|---|---|
| [Pi-hole](pihole.md) | DNS filtering and local DNS | Debian LXC, two instances | <span class="status">Operational</span> |
| [Nebula Sync](nebula-sync.md) | Pi-hole configuration synchronisation | Docker | <span class="status">Operational</span> |
| [Nginx Proxy Manager](nginx-proxy-manager.md) | Web reverse proxy | Docker | <span class="status">Operational</span> |
| [Homelab Helpdesk](helpdesk.md) | Household support tickets | Docker, with PostgreSQL | <span class="status">Operational</span> |
| [Uptime Kuma](uptime-kuma.md) | Service availability monitoring | Docker | <span class="status">Operational</span> |
| [Homarr](homarr.md) | Homelab dashboard | Docker | <span class="status">Operational</span> |
| [n8n](n8n.md) | Workflow automation and reporting | Docker Compose | <span class="status">Operational</span> |
| [Jellyfin](jellyfin.md) | Media server | Native, Ubuntu Server VM | <span class="status">Operational</span> <span class="status status--planned">Storage planned</span> |

Each service page explains its purpose, deployment approach and operational notes without exposing private configuration.

## By function

<div class="grid cards compact" markdown>

-   :material-dns-outline: **DNS and naming**

    [Pi-hole](pihole.md) &middot; [Nebula Sync](nebula-sync.md) &middot; [Nginx Proxy Manager](nginx-proxy-manager.md)

-   :material-bell-ring-outline: **Monitoring and support**

    [Uptime Kuma](uptime-kuma.md) &middot; [Homelab Helpdesk](helpdesk.md)

-   :material-robot-outline: **Automation**

    [n8n](n8n.md)

-   :material-monitor-dashboard: **Dashboard and media**

    [Homarr](homarr.md) &middot; [Jellyfin](jellyfin.md)

</div>

The [Operations Centre](../operations/operations-centre.md) is not a hosted service: it runs on the management workstation and shows the live state of the services above.

For how the pieces connect, see the [architecture overview](../architecture/overview.md). For where the Docker-hosted services run, see the [Docker environment](../infrastructure/docker.md).
