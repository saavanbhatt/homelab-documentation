---
description: Jellyfin media server, installed natively on a dedicated Ubuntu Server VM, with media storage expansion planned.
---

# Jellyfin

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span> <span class="status status--planned">Storage planned</span></dd></div>
  <div><dt>Category</dt><dd>Media</dd></div>
  <div><dt>Runs on</dt><dd>Native install, Ubuntu Server VM</dd></div>
  <div><dt>Project</dt><dd><a href="https://jellyfin.org/docs/">Jellyfin documentation</a></dd></div>
</dl>

## Purpose

Jellyfin is a self-hosted media server used to organise and stream personal media libraries across compatible devices.

## Deployment

Jellyfin is installed natively on an Ubuntu Server virtual machine rather than running in Docker. This was a deliberate deployment choice for this environment.

Movie and television library locations are prepared on the server. The libraries can be populated as storage becomes available.

## Storage roadmap

A dedicated multi-drive enclosure is being considered for media storage. The intended design is to connect storage to a Proxmox host and provide it to the media VM over network storage, subject to compatibility and reliability testing.

!!! planned "Not yet deployed"
    The enclosure and shared-storage design are not yet documented as deployed. See [storage](../infrastructure/storage.md) for the planned path.

## Future improvements

- Acquire and configure dedicated storage.
- Test media playback with representative files.
- Evaluate hardware-accelerated transcoding if required.
- Consider companion media-management services after storage is established.

Official project: [Jellyfin documentation](https://jellyfin.org/docs/).

**Related:** [Storage](../infrastructure/storage.md) &middot; [Virtualisation](../architecture/virtualisation.md) &middot; [Roadmap](../roadmap/index.md)
{ .related }
