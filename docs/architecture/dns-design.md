---
description: DNS architecture - primary and secondary Pi-hole resolvers, Nebula Sync, and Tailscale split DNS for remote access.
---

# DNS design

## Overview

Name resolution is provided by two Pi-hole instances. The second instance provides an additional DNS endpoint if the primary is unavailable.

Nebula Sync is used to synchronise selected Pi-hole configuration and local DNS records between the instances.

## Request flow

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart LR
    subgraph Home["On the home network"]
        Client["Client device"]
    end
    subgraph Away["Away from home"]
        RClient["Approved Tailscale device"]
    end
    subgraph DNS["Pi-hole DNS"]
        P1["Primary Pi-hole"]
        P2["Secondary Pi-hole"]
    end
    NS["Nebula Sync<br/>Docker, application server"]
    Up["Filtered upstream resolver"]
    Client -- "primary" --> P1
    Client -. "secondary" .-> P2
    RClient -- "split DNS for the<br/>private domain" --> DNS
    NS -. "syncs selected records,<br/>lists and groups" .- DNS
    DNS --> Up
    classDef grp fill:none,stroke:#6b7a8c
    class Home,Away,DNS grp
```

</div>

Conceptual view. Client resolver selection and failover behaviour depend on each operating system and on the network configuration.
{ .diagram-note }

!!! verify "Not yet verified: which clients use the Pi-hole resolvers"
    The diagram shows the intended design. Which household devices actually use Pi-hole today depends on the DNS server the router hands out and on per-device settings, and this has not been confirmed for this page. See the matching note in [network design](network-design.md).

## Synchronisation

Nebula Sync keeps selected configuration aligned between the primary and secondary Pi-hole instances. Synchronisation is scheduled, and logs are checked when changes do not appear on both instances.

## Remote DNS

Tailscale split DNS directs queries for the private homelab domain to the Pi-hole resolvers. This allows approved Tailscale devices to use the same friendly service names while away from the home network.

## Security and privacy

This page does not publish the private DNS suffix, resolver addresses, dashboard URLs, blocklists or administrative credentials.

Official references:

- [Pi-hole documentation](https://docs.pi-hole.net/)
- [Nebula Sync project](https://github.com/lovelaze/nebula-sync)
- [Tailscale DNS](https://tailscale.com/kb/1054/dns/)

**Related:** [Pi-hole](../services/pihole.md) &middot; [Nebula Sync](../services/nebula-sync.md) &middot; [Remote access](remote-access.md) &middot; [Troubleshooting name resolution](../operations/troubleshooting.md)
{ .related }
