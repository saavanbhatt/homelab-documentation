---
description: Project roadmap separating deployed functionality from planned and in-progress work.
---

# Project roadmap

This roadmap distinguishes deployed functionality from work that is still planned. It should be updated when a project is completed or priorities change.

<div class="status-key">
  <span class="item"><span class="status">Operational</span> done and in use</span>
  <span class="item"><span class="status status--dev">In development</span> work has started</span>
  <span class="item"><span class="status status--planned">Planned</span> not yet started</span>
</div>

## Completed

- [x] Two-host Proxmox environment.
- [x] Primary and secondary Pi-hole DNS.
- [x] Nebula Sync for selected Pi-hole configuration.
- [x] Nginx Proxy Manager for internal web applications.
- [x] Homelab Helpdesk with PostgreSQL.
- [x] Automated Helpdesk database dumps.
- [x] Uptime Kuma monitoring.
- [x] Pushover outage and recovery notifications.
- [x] Uptime Kuma to Helpdesk ticket lifecycle automation.
- [x] Homarr dashboard installed and populated.
- [x] Jellyfin installed natively on a dedicated VM.
- [x] Tailscale subnet routing and remote split DNS.

## Planned or in progress

| Item | Area | State |
|---|---|---|
| Complete and maintain public technical documentation | Documentation | <span class="status status--dev">In development</span> |
| Refine the Homarr dashboard and add documentation shortcuts | Services | <span class="status status--planned">Planned</span> |
| Expand media storage using a suitable multi-drive enclosure | Storage | <span class="status status--planned">Planned</span> |
| Configure and validate shared storage for the media server | Storage | <span class="status status--planned">Planned</span> |
| Test Helpdesk database restoration | Recovery | <span class="status status--planned">Planned</span> |
| Improve and test broader VM and container backup coverage | Recovery | <span class="status status--planned">Planned</span> |
| Consider n8n for additional automation | Automation | <span class="status status--planned">Planned</span> |

!!! note "How items are marked"
    Only mark an item complete after it has been implemented and tested. Keep future ideas in the planned section until they are genuinely deployed. An item is marked *in development* only once work on it has demonstrably started.

**Related:** [Storage](../infrastructure/storage.md) &middot; [Backups and recovery](../operations/backups.md) &middot; [Technical decisions](../development/decisions.md)
{ .related }
