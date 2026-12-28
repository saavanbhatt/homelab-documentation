---
description: Routine maintenance tasks and the change process used to keep the homelab reliable.
---

# Maintenance

## Routine maintenance

A simple maintenance routine helps keep the homelab reliable:

- [ ] Review Proxmox host and guest resource usage.
- [ ] Apply operating-system security updates.
- [ ] Review Docker service updates before deploying them.
- [ ] Check Pi-hole synchronisation status.
- [ ] Review Uptime Kuma alerts and monitor history.
- [ ] Review n8n workflow execution history and confirm scheduled reports are being delivered.
- [ ] Confirm scheduled backups are completing.
- [ ] Check storage capacity.

## Before making changes

<div class="diagram" markdown>

```mermaid
flowchart TD
    A["Understand which host<br/>or service is affected"] --> B{"Could it interrupt DNS<br/>or remote access?"}
    B -- "Yes" --> C["Plan the change for a quiet time<br/>and know how to roll back"]
    B -- "No" --> D
    C --> D["Confirm a recent backup exists<br/>for important data"]
    D --> E["Make one logical change"]
    E --> F["Verify the service"]
    F --> G["Update the documentation<br/>if behaviour changed"]
```

</div>

1. Understand which host or service is affected.
2. Check whether the change could interrupt DNS or remote access.
3. Confirm a recent backup exists for important data.
4. Make one logical change at a time.
5. Verify the service after the change.
6. Update the documentation if the architecture or behaviour changed.

!!! tip "DNS and remote access first"
    Pi-hole and the Tailscale subnet router are the two services that other things depend on. Change one resolver at a time so the other keeps answering, and test the result before touching the second.

## Change records

Significant changes should be recorded in the repository's development notes or commit history. Do not include secrets or sensitive command output.

**Related:** [Backups and recovery](backups.md) &middot; [n8n](../services/n8n.md) &middot; [Docker environment](../infrastructure/docker.md) &middot; [Monitoring and alerting](monitoring.md)
{ .related }
