# Virtualisation

## Platform

The environment uses Proxmox Virtual Environment (Proxmox VE) on two physical computers. Proxmox provides the management layer for virtual machines and Linux containers.

The two hosts allow services to be distributed rather than placing every workload on one machine.

## Workload placement

The current layout includes:

| Workload | Form | Purpose |
|---|---|---|
| Application server | Ubuntu Server VM | Docker-based applications |
| Primary DNS | Debian LXC | Pi-hole |
| Secondary DNS | Debian LXC | Pi-hole |
| Media server | Ubuntu Server VM | Native Jellyfin installation |
| Remote-access router | Debian LXC | Tailscale subnet routing |

The table describes roles only. Hostnames, IDs, addresses and detailed resource allocations are intentionally omitted from this public site.

## Why use both VMs and containers?

- **Virtual machines** provide a separate guest operating system and are useful for workloads that benefit from stronger isolation or a conventional server environment.
- **Linux containers (LXC)** are lightweight and useful for focused Linux services such as DNS.

## Operational considerations

- Keep Proxmox hosts and guest systems updated.
- Record resource allocations and storage usage in private operational notes.
- Back up important guests and application data.
- Test restores rather than relying only on successful backup jobs.
- Avoid publishing management interfaces to the public internet.

Official reference: [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/).
