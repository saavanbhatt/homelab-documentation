---
description: Current local SSD-backed storage and the planned multi-drive media enclosure.
---

# Storage

## Current state

<span class="status">Operational</span>

The Proxmox hosts and virtual machines use local SSD-backed storage. Application data is persisted using the relevant VM disks and Docker volumes.

Jellyfin has dedicated library directories prepared on its media server, but a separate multi-drive media enclosure has not yet been deployed.

## Planned expansion

<span class="status status--planned">Planned</span>

A multi-bay direct-attached storage enclosure is being evaluated for media storage. The proposed approach is to connect it to a Proxmox host and share storage to the media VM over the network.

<div class="diagram" markdown>

```mermaid
flowchart TB
    A["Select and acquire the enclosure"]:::planned --> B["Check drive health and compatibility"]:::planned
    B --> C["Connect to a Proxmox host"]:::planned
    C --> D["Share storage to the media VM over the network"]:::planned
    D --> E["Point Jellyfin libraries at the shared storage"]:::planned
    E --> F["Consider companion media-management services"]:::planned
    classDef planned stroke:#a99bff,stroke-dasharray:5 4
```

</div>

Every step is planned. This design remains unbuilt and will be documented in detail after the hardware is selected, connected and tested.
{ .diagram-note }

## Design considerations

- Check enclosure compatibility with the host operating system.
- Inspect the health of reused hard drives before use.
- Avoid relying on a single disk or RAID configuration as a backup.
- Plan for disk failure and recovery.
- Monitor filesystem capacity and SMART health.
- Keep important data backed up separately.

!!! info "Kept private"
    No disk serial numbers, device paths or private mount configuration should be published.

**Related:** [Jellyfin](../services/jellyfin.md) &middot; [Backups and recovery](../operations/backups.md) &middot; [Roadmap](../roadmap/index.md)
{ .related }
