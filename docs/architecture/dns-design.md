# DNS design

## Overview

Name resolution is provided by two Pi-hole instances. The second instance provides an additional DNS endpoint if the primary is unavailable.

Nebula Sync is used to synchronise selected Pi-hole configuration and local DNS records between the instances.

## Request flow

```mermaid
flowchart TD
    Client[Client device]
    DNS[Configured DNS resolver]
    P1[Primary Pi-hole]
    P2[Secondary Pi-hole]
    Upstream[Configured upstream resolver]

    Client --> DNS
    DNS --> P1
    DNS --> P2
    P1 --> Upstream
    P2 --> Upstream
```

Client devices are configured to use the available DNS resolvers. The diagram is conceptual; actual client resolver selection and failover behaviour depend on the operating system and network configuration.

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
