---
description: Selected design decisions for the homelab and the reasoning behind each.
---

# Technical decisions

This page records selected design choices and the reasoning behind them. It is not a substitute for the private configuration.

| Area | Decision | Reasoning |
|---|---|---|
| Platform | Two Proxmox hosts | Distribute workloads and provide room to separate infrastructure roles. |
| DNS | Pi-hole on Linux containers | Lightweight deployment for focused DNS services. |
| DNS | Secondary Pi-hole | Provide an additional DNS resolver endpoint. |
| DNS | Nebula Sync | Reduce manual duplication of selected Pi-hole configuration. |
| Access | Nginx Proxy Manager | Provide a graphical interface for managing internal reverse-proxy hosts. |
| Access | Tailscale subnet routing | Enable private remote access without exposing application ports publicly. |
| Applications | Docker Compose for application services | Keep application deployments organised and reproducible. |
| Applications | Native Jellyfin installation | Deliberate choice to run Jellyfin directly on its media VM rather than in Docker. |
| Monitoring | Dashboard on the native GNOME lock screen | Show infrastructure health across two displays while GNOME's own authentication stays in control. |
| Monitoring | Separate collector and extension, joined by a local file | Keep credentials and network access out of the graphical layer. |
| Monitoring | Alerting stays with Uptime Kuma | Notifications and tickets continue when the workstation is suspended or unavailable. |
| Documentation | MkDocs Material | Generate a searchable, navigable documentation website from Markdown. |

!!! note "Decisions change"
    Decisions may change as the homelab evolves. Update this page when a significant architectural choice is made or replaced.

**Related:** [Operations Centre](../operations/operations-centre.md) &middot; [Architecture overview](../architecture/overview.md) &middot; [Roadmap](../roadmap/index.md)
{ .related }
