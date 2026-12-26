---
description: Debian and Ubuntu Server systems used for the homelab's containers and virtual machines.
---

# Linux systems

## Operating systems

The homelab uses Debian and Ubuntu Server for Linux containers and virtual machines.

| Distribution | Used for | Examples |
|---|---|---|
| Debian | Linux containers (LXC) | Pi-hole, Tailscale subnet router |
| Ubuntu Server | Virtual machines | Application server (Docker), media server (Jellyfin) |

These systems host DNS, application, media and remote-access workloads.

## Administration

Linux systems are administered using standard server-management tools and SSH where appropriate. Administrative access should be limited to trusted devices and protected with strong authentication.

## Maintenance

- Apply security updates regularly.
- Remove unused packages and services.
- Monitor disk space and memory.
- Review system logs when troubleshooting.
- Keep service-specific configuration backed up.
- Avoid storing credentials in shell history or public documentation.

!!! info "Kept private"
    Exact usernames, hostnames, addresses and SSH configuration are kept private.

**Related:** [Virtualisation](../architecture/virtualisation.md) &middot; [Maintenance](../operations/maintenance.md) &middot; [Security practices](../operations/security.md)
{ .related }
