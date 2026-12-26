# Architecture overview

The homelab is built around two physical Proxmox hosts connected to a private home network. Virtual machines and Linux containers provide isolated environments for individual services.

The design separates core infrastructure services (such as DNS and virtualisation) from application services (such as monitoring, helpdesk and media).

## High-level layout

```mermaid
flowchart TB
    Internet((Internet))
    Router[Home router and LAN]
    Switch[Network switch]
    PVE1[Proxmox host 1]
    PVE2[Proxmox host 2]
    Docker[Application services VM]
    DNS1[Pi-hole DNS 1]
    DNS2[Pi-hole DNS 2]
    Media[Media server VM]
    TS[Tailscale subnet router]

    Internet --- Router
    Router --- Switch
    Switch --- PVE1
    Switch --- PVE2
    PVE1 --- Docker
    PVE1 --- DNS2
    PVE2 --- DNS1
    PVE2 --- Media
    PVE2 --- TS
```

This is a conceptual diagram, not a detailed network map. It intentionally excludes private IP addresses and exact host-level configuration.

## Design goals

1. Keep household services available on the private network.
2. Keep DNS available if one Pi-hole instance is unavailable.
3. Monitor important services and deliver actionable alerts.
4. Provide secure remote access without exposing application ports to the public internet.
5. Keep service deployment and maintenance understandable.
6. Document recovery and future expansion.

## Current and planned components

| Component | Status |
|---|---|
| Two Proxmox hosts | Operational |
| Primary and secondary Pi-hole | Operational |
| Nebula Sync | Operational |
| Docker application host | Operational |
| Reverse proxy | Operational |
| Monitoring and notifications | Operational |
| Helpdesk ticket automation | Operational |
| Tailscale remote access | Operational |
| Jellyfin media server | Operational |
| Dedicated multi-disk storage enclosure | Planned |

See [virtualisation](virtualisation.md), [network design](network-design.md) and [DNS design](dns-design.md) for more detail.
