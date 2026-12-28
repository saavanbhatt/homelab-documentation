---
description: Docker Compose on a dedicated Ubuntu Server VM hosts the proxy, helpdesk, monitoring, dashboard, automation and DNS-sync services.
---

# Docker environment

## Purpose

Docker Compose is used to deploy and manage several application services on a dedicated Ubuntu Server virtual machine.

This keeps application deployment separate from the Proxmox management layer and allows related services to be maintained through individual Compose projects.

## Service architecture

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart TB
    subgraph Host["Application server - Ubuntu Server VM running Docker Compose"]
        NPM["Nginx Proxy Manager"]
        subgraph HD["Homelab Helpdesk"]
            App["Application"]
            DB[("PostgreSQL")]
        end
        Kuma["Uptime Kuma"]
        Homarr["Homarr"]
        n8n["n8n and task runner"]
        Nebula["Nebula Sync"]
    end
    Jelly["Jellyfin<br/>separate VM, native install"]
    Pi["Pi-hole instances<br/>LXC"]
    Push["Pushover"]
    Mail["Gmail email"]
    NPM --> App
    NPM --> Kuma
    NPM --> Jelly
    App --- DB
    Kuma -- "webhook events" --> App
    Kuma -- "alerts" --> Push
    n8n -- "failure alerts" --> Push
    n8n -- "daily health report and failure email" --> Mail
    Nebula -.- Pi
    classDef grp fill:none,stroke:#6b7a8c
    class Host,HD grp
```

</div>

Services outside the Docker host are shown without a surrounding box. Jellyfin is intentionally installed natively on a separate virtual machine.
{ .diagram-note }

## Current services

| Service | Role | Notes |
|---|---|---|
| [Nginx Proxy Manager](../services/nginx-proxy-manager.md) | Reverse proxy | Routes friendly names to backends |
| [Homelab Helpdesk](../services/helpdesk.md) | Support tickets | Runs with its PostgreSQL database |
| [Uptime Kuma](../services/uptime-kuma.md) | Monitoring | Persistent application data |
| [Homarr](../services/homarr.md) | Dashboard | Central entry point to services and management interfaces |
| [n8n](../services/n8n.md) | Automation | Scheduled health report and workflow failure notifications |
| [Nebula Sync](../services/nebula-sync.md) | Pi-hole synchronisation | Configured through a protected environment file |

## Operational practices

- Keep each application in its own organised project directory.
- Store secrets in protected environment files, not in Git.
- Use persistent volumes for application data.
- Review changes before applying Compose updates.
- Check logs and service health after upgrades.
- Back up persistent data and test restoration.

## Everyday commands

Illustrative commands for a Compose project, run from that project's directory. Replace the placeholder with a real service name.

=== "Check state"

    ```bash
    docker compose ps
    docker compose logs --tail=100 <service>
    ```

=== "Update a service"

    ```bash
    docker compose pull
    docker compose up -d
    docker compose ps
    ```

=== "Never do this casually"

    ```bash
    # Removes containers AND named volumes - this deletes application data.
    docker compose down -v
    ```

!!! warning "Protect persistent data"
    Take a backup before changing a project, and avoid any command that removes volumes unless deleting the data is the intention. Do not publish complete Compose output if it includes passwords, tokens, internal addresses or other sensitive values.

**Related:** [Virtualisation](../architecture/virtualisation.md) &middot; [Services overview](../services/index.md) &middot; [Maintenance](../operations/maintenance.md)
{ .related }
