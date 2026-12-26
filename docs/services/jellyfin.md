# Jellyfin

**Category:** Media  
**Status:** Operational; storage expansion planned

## Purpose

Jellyfin is a self-hosted media server used to organise and stream personal media libraries across compatible devices.

## Deployment

Jellyfin is installed natively on an Ubuntu Server virtual machine rather than running in Docker. This was a deliberate deployment choice for this environment.

Movie and television library locations are prepared on the server. The libraries can be populated as storage becomes available.

## Storage roadmap

A dedicated multi-drive enclosure is being considered for media storage. The intended design is to connect storage to a Proxmox host and provide it to the media VM over network storage, subject to compatibility and reliability testing.

The enclosure and shared-storage design are not yet documented as deployed.

## Future improvements

- Acquire and configure dedicated storage.
- Test media playback with representative files.
- Evaluate hardware-accelerated transcoding if required.
- Consider companion media-management services after storage is established.

Official project: [Jellyfin documentation](https://jellyfin.org/docs/).
