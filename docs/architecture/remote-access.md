---
description: Private remote access with a Tailscale subnet router - no router port forwarding, device approval and split DNS.
---

# Remote access

## Overview

Tailscale provides private remote access to the homelab. A dedicated Linux container acts as a subnet router, advertising the private home subnet to the tailnet.

This allows approved devices to reach services on the home LAN without exposing those services through router port forwarding.

## Architecture

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart LR
    Device["Approved remote device<br/>MFA-protected identity<br/>device approval enabled"]
    Tailnet(("Tailscale<br/>tailnet"))
    subgraph Home["Home network - no inbound port forwarding"]
        SR["Subnet router<br/>Debian LXC"]
        DNS["Pi-hole resolvers"]
        Svc["Internal services"]
    end
    Device --> Tailnet --> SR
    SR -- "advertised<br/>home subnet" --> Svc
    SR --> DNS
    Device -. "split DNS for the<br/>private domain" .-> Tailnet
    classDef grp fill:none,stroke:#6b7a8c
    class Home grp
```

</div>

The services stay on the private network. Tailscale provides an authenticated path to them for enrolled devices.
{ .diagram-note }

## Components

- Tailscale account with multi-factor authentication enabled at the identity provider.
- Dedicated subnet-router container.
- Advertised and approved home subnet route.
- Device approval enabled for newly added devices.
- Split DNS configured for the private homelab domain, using both Pi-hole resolvers.

## Access model

Only devices authenticated into the tailnet and approved under the device policy should be able to use the remote route. Existing devices and newly enrolled devices are managed through the Tailscale administration console.

!!! important "Remote access is not public exposure"
    Tailscale remote access is not the same as publishing a service to the public internet. The applications remain on the private network; Tailscale provides an authenticated path for enrolled devices.

## Operational checks

- [ ] Confirm the subnet route remains approved.
- [ ] Check that the subnet-router container is online.
- [ ] Test a private service name while connected from an external network.
- [ ] Confirm DNS resolution works over the tailnet.
- [ ] Review newly enrolled devices and remove devices that are no longer trusted.

Official reference: [Tailscale subnet routers](https://tailscale.com/kb/1019/subnets/).

**Related:** [DNS design](dns-design.md) &middot; [Network design](network-design.md) &middot; [Security practices](../operations/security.md) &middot; [Troubleshooting remote access](../operations/troubleshooting.md)
{ .related }
