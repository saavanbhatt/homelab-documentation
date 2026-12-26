---
description: Design of the private home network - reserved infrastructure addressing, local DNS names, reverse proxy and the security boundary.
---

# Network design

## Overview

The homelab operates on a private home LAN connected through a network switch and home router. Infrastructure systems use reserved addresses so that core services can be reached consistently.

IPv6 is not currently used in this environment.

## Topology

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart TB
    Internet((Internet))
    Remote["Approved remote devices"]
    subgraph LAN["Private home LAN - IPv4 only"]
        Router["Home router<br/>DHCP for household devices"]
        Switch["Network switch"]
        Clients["Household devices<br/>addresses from DHCP"]
        subgraph Infra["Infrastructure systems - reserved addresses outside the DHCP range"]
            DNS["Pi-hole resolvers<br/>local names"]
            Proxy["Nginx Proxy Manager<br/>friendly names"]
            Apps["Internal web<br/>applications"]
            TS["Tailscale<br/>subnet router"]
        end
    end
    Internet --- Router --- Switch
    Switch --- Clients
    Switch --- Infra
    Clients -- "name lookups" --> DNS
    Clients -- "web requests" --> Proxy
    Proxy --> Apps
    Remote -. "authenticated tailnet" .-> TS
    classDef grp fill:none,stroke:#6b7a8c
    class LAN,Infra grp
```

</div>

The router performs DHCP only for the dynamic range. No router port forwarding is configured, so the dashed Tailscale path is the only route in from outside.
{ .diagram-note }

!!! verify "Not yet verified: how household devices pick their DNS server"
    Whether each household device currently uses the Pi-hole resolvers, or is still handed the router's own DNS server, depends on the DNS setting the router gives out through DHCP and on any per-device settings. Confirm the current state before relying on local names from every device, and record the outcome here. Android Private DNS and browser-level DNS-over-HTTPS can also bypass Pi-hole on a device.

## Design principles

- Keep infrastructure addresses separate from the router's dynamic DHCP allocation range.
- Use local DNS names for convenient access to household services.
- Avoid unnecessary inbound internet exposure.
- Use Tailscale for authenticated remote access rather than router port forwarding.
- Keep management interfaces accessible only from trusted networks or approved remote devices.

## Service access

Local applications are reached using friendly internal names. A reverse proxy directs selected web requests to the appropriate backend service.

The exact internal domain, addresses, hostnames and proxy mappings are deliberately not included in this public document.

!!! info "Security boundary"
    This public site describes the design at a high level. Exact firewall rules, router settings, internal addressing and management endpoints belong in private documentation.

**Related:** [DNS design](dns-design.md) &middot; [Remote access](remote-access.md) &middot; [Nginx Proxy Manager](../services/nginx-proxy-manager.md)
{ .related }
