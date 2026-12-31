---
description: High-level architecture of the homelab - two Proxmox hosts, a private home network and the services that run on them.
---

# Architecture overview

The homelab is built around two physical Proxmox hosts connected to a private home network. Virtual machines and Linux containers provide isolated environments for individual services.

The design separates core infrastructure services (such as DNS and virtualisation) from application services (such as monitoring, helpdesk and media).

## Physical layout

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart TB
    Internet((Internet))
    subgraph LAN["Private home network"]
        Router["Home router<br/>DHCP and LAN gateway"]
        Switch["Network switch"]
        subgraph PVE["Proxmox VE hosts"]
            PVE1["Proxmox host 1"]
            PVE2["Proxmox host 2"]
        end
    end
    Storage["Multi-bay storage enclosure<br/>(planned)"]:::planned
    Internet --- Router --- Switch
    Switch --- PVE1
    Switch --- PVE2
    PVE -.- Storage
    classDef grp fill:none,stroke:#6b7a8c
    classDef planned stroke:#a99bff,stroke-dasharray:5 4
    class LAN,PVE grp
```

</div>

Dashed outline: planned, not yet deployed. The storage enclosure is attached to a Proxmox host only once it has been selected and tested.
{ .diagram-note }

The diagrams on this site are conceptual. They intentionally exclude private IP addresses, hostnames and exact host-level configuration.

## How the services connect

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart TB
    subgraph Access["Who connects"]
        Household["Household devices"]
        Remote["Approved remote devices"]
    end
    subgraph Core["Core network services"]
        TS["Tailscale<br/>subnet router"]
        DNS["Pi-hole DNS<br/>primary and secondary"]
        Proxy["Nginx Proxy Manager"]
    end
    subgraph Apps["Application services"]
        HD["Homelab Helpdesk"]
        Kuma["Uptime Kuma"]
        n8n["n8n automation"]
        Jelly["Jellyfin"]
    end
    Household -- "name lookups" --> DNS
    Household -- "web requests" --> Proxy
    Remote -- "tailnet" --> TS
    TS --> DNS
    TS --> Proxy
    Proxy --> HD
    Proxy --> Kuma
    Proxy --> Jelly
    Kuma -- "webhook events" --> HD
    n8n -- "health reports and failure alerts" --> MailPush["Email and Pushover"]
    classDef grp fill:none,stroke:#6b7a8c
    class Access,Core,Apps grp
```

</div>

Web applications are reached by friendly names resolved by Pi-hole and routed by Nginx Proxy Manager.
{ .diagram-note }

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
| Two Proxmox hosts | <span class="status">Operational</span> |
| Primary and secondary Pi-hole | <span class="status">Operational</span> |
| Nebula Sync | <span class="status">Operational</span> |
| Docker application host | <span class="status">Operational</span> |
| Reverse proxy | <span class="status">Operational</span> |
| Monitoring and notifications | <span class="status">Operational</span> |
| Helpdesk ticket automation | <span class="status">Operational</span> |
| n8n reporting and failure notifications | <span class="status">Operational</span> |
| Homarr dashboard | <span class="status">Operational</span> |
| Operations Centre on the management workstation | <span class="status">Operational</span> |
| Tailscale remote access | <span class="status">Operational</span> |
| Jellyfin media server | <span class="status">Operational</span> |
| Dedicated multi-disk storage enclosure | <span class="status status--planned">Planned</span> |

## Management workstation

A dedicated Ubuntu Desktop management workstation runs the [Operations Centre](../operations/operations-centre.md). It collects infrastructure measurements and shows them on a native dual-monitor lock-screen dashboard. It is separate from the server-side monitoring and alerting path, so alerts do not depend on it. See its [architecture](../operations/operations-centre.md#architecture).

**Related:** [Virtualisation](virtualisation.md) &middot; [Network design](network-design.md) &middot; [DNS design](dns-design.md) &middot; [Remote access](remote-access.md) &middot; [Operations Centre](../operations/operations-centre.md) &middot; [Roadmap](../roadmap/index.md)
{ .related }
