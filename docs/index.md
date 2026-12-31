---
title: Personal Homelab Infrastructure
description: Public documentation of a personal homelab built on Proxmox, Pi-hole, Docker, Uptime Kuma, Tailscale and a custom helpdesk.
hide:
  - navigation
  - toc
---

<section class="hero" markdown>

<p class="hero__eyebrow">Personal infrastructure &middot; public documentation</p>

# Personal homelab infrastructure

<p class="hero__lead">Two Proxmox hosts, redundant Pi-hole DNS, a Docker application server, monitoring that opens its own support tickets, and private remote access over Tailscale. Built to learn infrastructure administration, and run day to day.</p>

[Explore the architecture :material-arrow-right:](architecture/overview.md){ .md-button .md-button--primary }
[Service status](#service-status){ .md-button }
[Roadmap](roadmap/index.md){ .md-button }
[Operations Centre](operations/operations-centre.md){ .md-button }

<div class="stats">
  <div><b>2</b><span>Proxmox VE hosts</span></div>
  <div><b>2</b><span>Pi-hole DNS resolvers</span></div>
  <div><b>8</b><span>documented services</span></div>
  <div><b>0</b><span>inbound port forwards</span></div>
</div>

</section>

## Operations Centre

A custom dashboard on the native GNOME lock screen of the management workstation. It shows live infrastructure health across two displays, and was released after live integration and acceptance testing.

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Release</dt><dd>v1.1.0, 31 December 2026</dd></div>
  <div><dt>Sources</dt><dd>Proxmox VE, Pi-hole, Uptime Kuma, direct checks</dd></div>
  <div><dt>Built with</dt><dd>Python, GJS and systemd</dd></div>
</dl>

[:octicons-arrow-right-24: Explore the project](operations/operations-centre.md)

## The environment

Everything runs on a private home network. Two physical Proxmox hosts carry the virtual machines and Linux containers; remote access is an authenticated Tailscale path rather than anything published to the internet.

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart TB
    Internet((Internet))
    Remote["Approved remote devices"]
    subgraph Home["Private home network"]
        Router["Home router<br/>DHCP"]
        Switch["Network switch"]
        H1["Proxmox host 1"]
        H2["Proxmox host 2"]
        APP["Application server VM<br/>Docker Compose services"]
        DNS2["Secondary Pi-hole<br/>LXC"]
        DNS1["Primary Pi-hole<br/>LXC"]
        MEDIA["Media server VM<br/>Jellyfin"]
        TS["Tailscale subnet router<br/>LXC"]
    end
    Internet --- Router --- Switch
    Switch --- H1
    Switch --- H2
    H1 --- APP
    H1 --- DNS2
    H2 --- DNS1
    H2 --- MEDIA
    H2 --- TS
    Remote -. "Tailscale" .-> TS
    classDef grp fill:none,stroke:#6b7a8c
    class Home grp
```

</div>

Conceptual view only: no addresses, hostnames or exact configuration are published. Guest placement is shown as last recorded.
{ .diagram-note }

## Service status

<div class="status-key">
  <span class="item"><span class="status">Operational</span> deployed and in use</span>
  <span class="item"><span class="status status--dev">In development</span> work has started</span>
  <span class="item"><span class="status status--planned">Planned</span> not yet built</span>
  <span class="item"><span class="status status--verify">Not verified</span> needs confirming</span>
</div>

| Component | Role | Runs on | Status |
|---|---|---|---|
| [Proxmox VE](architecture/virtualisation.md) | Virtualisation platform | Two physical hosts | <span class="status">Operational</span> |
| [Pi-hole](services/pihole.md) | DNS filtering and local names | Debian LXC, two instances | <span class="status">Operational</span> |
| [Nebula Sync](services/nebula-sync.md) | Keeps the Pi-hole instances aligned | Docker | <span class="status">Operational</span> |
| [Nginx Proxy Manager](services/nginx-proxy-manager.md) | Reverse proxy and friendly names | Docker | <span class="status">Operational</span> |
| [Homelab Helpdesk](services/helpdesk.md) | Household support tickets | Docker, with PostgreSQL | <span class="status">Operational</span> |
| [Uptime Kuma](services/uptime-kuma.md) | Availability monitoring and alerts | Docker | <span class="status">Operational</span> |
| [Tailscale](architecture/remote-access.md) | Private remote access | Debian LXC subnet router | <span class="status">Operational</span> |
| [Jellyfin](services/jellyfin.md) | Media server | Native, Ubuntu Server VM | <span class="status">Operational</span> <span class="status status--planned">Storage planned</span> |
| [Homarr](services/homarr.md) | Service dashboard | Docker | <span class="status">Operational</span> |
| [n8n](services/n8n.md) | Workflow automation and reporting | Docker Compose | <span class="status">Operational</span> |
| [Operations Centre](operations/operations-centre.md) | Lock-screen monitoring dashboard | Ubuntu Desktop management workstation | <span class="status">Operational</span> |
| [Media storage enclosure](infrastructure/storage.md) | Multi-drive media storage | Proxmox host, shared to the media VM | <span class="status status--planned">Planned</span> |
| [Helpdesk restore test](operations/backups.md) | Proving the database backups restore | Helpdesk database | <span class="status status--planned">Planned</span> |
| [Public documentation](roadmap/index.md) | This site | MkDocs and GitHub Pages | <span class="status status--dev">In development</span> |

## Technology

<div class="tech">
  <div class="tech__label">Platform</div><div><span class="chip">Proxmox VE</span><span class="chip">Debian</span><span class="chip">Ubuntu Server</span><span class="chip">Ubuntu Desktop</span><span class="chip">LXC</span></div>
  <div class="tech__label">Network and DNS</div><div><span class="chip">Pi-hole</span><span class="chip">Nebula Sync</span><span class="chip">Nginx Proxy Manager</span><span class="chip">Tailscale</span></div>
  <div class="tech__label">Applications</div><div><span class="chip">Docker Compose</span><span class="chip">Homelab Helpdesk</span><span class="chip">PostgreSQL</span><span class="chip">Homarr</span><span class="chip">n8n</span><span class="chip">Jellyfin</span></div>
  <div class="tech__label">Monitoring</div><div><span class="chip">Uptime Kuma</span><span class="chip">Pushover</span><span class="chip">n8n</span><span class="chip">Operations Centre</span><span class="chip">Python</span><span class="chip">GNOME Shell</span></div>
  <div class="tech__label">Documentation</div><div><span class="chip">MkDocs Material</span><span class="chip">GitHub Pages</span><span class="chip">GitHub Actions</span></div>
</div>

## Explore the documentation

<div class="grid cards compact" markdown>

-   :material-server-network: **Architecture**

    Hosts, network, DNS and remote access, with diagrams.

    [:octicons-arrow-right-24: Overview](architecture/overview.md)

-   :material-application-cog-outline: **Services**

    What runs, where it runs and how it is operated.

    [:octicons-arrow-right-24: Service catalogue](services/index.md)

-   :material-cube-outline: **Infrastructure**

    Docker, Linux systems and storage.

    [:octicons-arrow-right-24: Infrastructure](infrastructure/index.md)

-   :material-clipboard-check-outline: **Operations**

    Backups, monitoring, the Operations Centre, maintenance, security and troubleshooting.

    [:octicons-arrow-right-24: Operations](operations/index.md)

-   :material-notebook-outline: **Development**

    The design decisions behind the environment, and why.

    [:octicons-arrow-right-24: Technical decisions](development/decisions.md)

-   :material-map-marker-path: **Roadmap**

    What is finished, what is planned, and what is in progress.

    [:octicons-arrow-right-24: Roadmap](roadmap/index.md)

</div>

## Project principles

<ul class="principles">
  <li><strong>Private by default</strong>Services are intended for local or authenticated private access, not public exposure.</li>
  <li><strong>Understandable operations</strong>Clear configurations and manageable tools are preferred over unnecessary complexity.</li>
  <li><strong>Resilience</strong>Redundant DNS, monitoring, notifications and backups are used where practical.</li>
  <li><strong>Documented decisions</strong>What is deployed, why it was chosen and what remains planned are all recorded.</li>
  <li><strong>Protected information</strong>Credentials, tokens, private addresses and sensitive exports are never published.</li>
</ul>

!!! warning "Public documentation"
    This site deliberately omits private network details and secrets. It is not an operational runbook containing live credentials or exact internal connection information.
