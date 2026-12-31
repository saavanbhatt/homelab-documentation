---
description: What is backed up today, what is still planned, and the principles for recovering data safely.
---

# Backups and recovery

## Backup coverage

| Data | Method | State |
|---|---|---|
| Homelab Helpdesk database | Automated compressed dumps, rolling local retention | <span class="status">Operational</span> |
| Helpdesk restore procedure | Full test restoration | <span class="status status--planned">Planned</span> |
| Proxmox VM and container backups | No backup coverage configured yet | <span class="status status--planned">Planned</span> |
| Copies on separate storage | Critical backups kept off the source host | <span class="status status--planned">Planned</span> |

Homelab Helpdesk has an automated database backup process. Compressed database dumps are retained locally with a limited rolling retention period.

!!! warning "Local backups are not disaster recovery"
    This protects ticket data against some application-level failures, but a local backup on the same host is not a complete disaster-recovery strategy.

!!! planned "Not yet configured: guest backup coverage"
    Backup coverage for the VMs and containers has not been configured yet. The [Operations Centre](operations-centre.md) keeps this gap visible, but does not resolve it. Improving and testing coverage is on the [roadmap](../roadmap/index.md#planned-or-in-progress).

## Recovery principles

1. Identify the data and service that need recovery.
2. Confirm that a suitable backup exists.
3. Check backup integrity before attempting restoration.
4. Restore into a controlled environment where practical.
5. Verify application functionality and data consistency.
6. Record the outcome and update the recovery procedure.

## Planned improvements

- [ ] Test a full Helpdesk database restoration.
- [ ] Configure and test backup coverage for important VMs and containers.
- [ ] Keep copies of critical backups on separate storage.
- [ ] Document recovery priorities and dependencies.
- [ ] Periodically test that backups are usable.

**Related:** [Operations Centre](operations-centre.md) &middot; [Helpdesk](../services/helpdesk.md) &middot; [Storage](../infrastructure/storage.md) &middot; [Maintenance](maintenance.md) &middot; [Roadmap](../roadmap/index.md)
{ .related }
