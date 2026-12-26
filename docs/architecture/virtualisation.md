---
description: Proxmox VE virtualisation on two physical hosts - virtual machines, Linux containers and workload placement.
---

# Virtualisation

## Platform

The environment uses Proxmox Virtual Environment (Proxmox VE) on two physical computers. Proxmox provides the management layer for virtual machines and Linux containers.

The two hosts allow services to be distributed rather than placing every workload on one machine.

## Workload placement

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart LR
    subgraph H1["Proxmox host 1"]
        direction TB
        APP["Application server<br/>Ubuntu Server VM<br/>Docker Compose"]:::vm
        DNS2["Secondary Pi-hole<br/>Debian LXC"]:::lxc
    end
    subgraph H2["Proxmox host 2"]
        direction TB
        DNS1["Primary Pi-hole<br/>Debian LXC"]:::lxc
        MEDIA["Media server<br/>Ubuntu Server VM<br/>Jellyfin, native install"]:::vm
        TS["Tailscale subnet router<br/>Debian LXC"]:::lxc
    end
    H1 ~~~ H2
    classDef grp fill:none,stroke:#6b7a8c
    classDef vm stroke:#6cb6ff,stroke-width:2px
    classDef lxc stroke:#3fb950,stroke-width:2px
    class H1,H2 grp
```

</div>

Blue outline: virtual machine. Green outline: Linux container (LXC).
{ .diagram-note }

!!! verify "Not yet verified: which guest runs on which host"
    The split of guests across the two hosts follows the placement recorded when the original overview diagram was drawn. Confirm it against Proxmox after any migration, and correct the diagram if a guest has moved. The placement affects how much of the environment one host failure would take down: for example, the two Pi-hole instances are deliberately on different hosts.

The table summarises roles only. Hostnames, IDs, addresses and detailed resource allocations are intentionally omitted from this public site.

| Workload | Form | Purpose |
|---|---|---|
| Application server | Ubuntu Server VM | Docker-based applications |
| Primary DNS | Debian LXC | Pi-hole |
| Secondary DNS | Debian LXC | Pi-hole |
| Media server | Ubuntu Server VM | Native Jellyfin installation |
| Remote-access router | Debian LXC | Tailscale subnet routing |

## Why use both VMs and containers?

<div class="grid cards compact" markdown>

-   **Virtual machines**

    A separate guest operating system. Useful for workloads that benefit from stronger isolation or a conventional server environment.

-   **Linux containers (LXC)**

    Lightweight and quick to run. Useful for focused Linux services such as DNS.

</div>

## Operational considerations

- Keep Proxmox hosts and guest systems updated.
- Record resource allocations and storage usage in private operational notes.
- Back up important guests and application data.
- Test restores rather than relying only on successful backup jobs.
- Avoid publishing management interfaces to the public internet.

Official reference: [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/).

**Related:** [Architecture overview](overview.md) &middot; [Docker environment](../infrastructure/docker.md) &middot; [Backups and recovery](../operations/backups.md)
{ .related }
