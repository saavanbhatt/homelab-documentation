# Storage

## Current state

The Proxmox hosts and virtual machines use local SSD-backed storage. Application data is persisted using the relevant VM disks and Docker volumes.

Jellyfin has dedicated library directories prepared on its media server, but a separate multi-drive media enclosure has not yet been deployed.

## Planned expansion

A multi-bay direct-attached storage enclosure is being evaluated for media storage. The proposed approach is to connect it to a Proxmox host and share storage to the media VM over the network.

This design remains planned and will be documented in detail after the hardware is selected, connected and tested.

## Design considerations

- Check enclosure compatibility with the host operating system.
- Inspect the health of reused hard drives before use.
- Avoid relying on a single disk or RAID configuration as a backup.
- Plan for disk failure and recovery.
- Monitor filesystem capacity and SMART health.
- Keep important data backed up separately.

No disk serial numbers, device paths or private mount configuration should be published.
