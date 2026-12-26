# Technical decisions

This page records selected design choices and the reasoning behind them. It is not a substitute for the private configuration.

| Decision | Reasoning |
|---|---|
| Two Proxmox hosts | Distribute workloads and provide room to separate infrastructure roles. |
| Pi-hole on Linux containers | Lightweight deployment for focused DNS services. |
| Secondary Pi-hole | Provide an additional DNS resolver endpoint. |
| Nebula Sync | Reduce manual duplication of selected Pi-hole configuration. |
| Nginx Proxy Manager | Provide a graphical interface for managing internal reverse-proxy hosts. |
| Docker Compose for application services | Keep application deployments organised and reproducible. |
| Native Jellyfin installation | Deliberate choice to run Jellyfin directly on its media VM rather than in Docker. |
| Tailscale subnet routing | Enable private remote access without exposing application ports publicly. |
| MkDocs Material | Generate a searchable, navigable documentation website from Markdown. |

Decisions may change as the homelab evolves. Update this page when a significant architectural choice is made or replaced.
