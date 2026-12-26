# Personal Homelab

A practical, self-hosted environment used to learn, build and operate infrastructure technologies.

This project brings together virtualisation, Linux servers, network services, DNS, reverse proxying, monitoring, remote access and media services. The aim is to build a useful home environment while developing skills in infrastructure administration and troubleshooting.

<div class="grid cards" markdown>

-   :material-server: **Virtualisation**

    ---

    Proxmox VE hosts virtual machines and containers for the homelab services.

    [:octicons-arrow-right-24: Architecture](architecture/overview.md)

-   :material-lan: **Networking and DNS**

    ---

    A private LAN, redundant Pi-hole DNS instances and local service naming.

    [:octicons-arrow-right-24: DNS design](architecture/dns-design.md)

-   :material-monitor-dashboard: **Monitoring and support**

    ---

    Uptime Kuma monitoring, Pushover alerts and automated helpdesk ticket handling.

    [:octicons-arrow-right-24: Services](services/index.md)

-   :material-shield-lock: **Remote access**

    ---

    Tailscale subnet routing provides private access to the homelab while away.

    [:octicons-arrow-right-24: Remote access](architecture/remote-access.md)

</div>

## Project principles

- **Private by default:** services are intended for local or authenticated private access, not public exposure.
- **Understandable operations:** prefer clear configurations and manageable tools over unnecessary complexity.
- **Resilience:** use redundant DNS, monitoring, notifications and backups where practical.
- **Document decisions:** record what is deployed, why it was chosen and what remains planned.
- **Protect information:** never publish credentials, tokens, private addresses or sensitive configuration exports.

## Technology at a glance

| Area | Technology |
|---|---|
| Virtualisation | Proxmox VE |
| Server operating systems | Debian and Ubuntu Server |
| DNS filtering | Pi-hole |
| DNS synchronisation | Nebula Sync |
| Reverse proxy | Nginx Proxy Manager |
| Containers | Docker Compose |
| Monitoring | Uptime Kuma |
| Notifications | Pushover |
| Dashboard | Homarr |
| Helpdesk | Custom Homelab Helpdesk |
| Media server | Jellyfin |
| Remote access | Tailscale |
| Documentation | MkDocs Material and GitHub Pages |

## Project status

The core homelab services and remote access are operational. Storage expansion and selected improvements remain planned.

See the [project roadmap](roadmap/index.md) for the distinction between completed work and future plans.

!!! warning "Public documentation"
    This site deliberately omits private network details and secrets. It is not an operational runbook containing live credentials or exact internal connection information.
