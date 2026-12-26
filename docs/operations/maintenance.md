# Maintenance

## Routine maintenance

A simple maintenance routine helps keep the homelab reliable:

- Review Proxmox host and guest resource usage.
- Apply operating-system security updates.
- Review Docker service updates before deploying them.
- Check Pi-hole synchronisation status.
- Review Uptime Kuma alerts and monitor history.
- Confirm scheduled backups are completing.
- Check storage capacity.

## Before making changes

1. Understand which host or service is affected.
2. Check whether the change could interrupt DNS or remote access.
3. Confirm a recent backup exists for important data.
4. Make one logical change at a time.
5. Verify the service after the change.
6. Update the documentation if the architecture or behaviour changed.

## Change records

Significant changes should be recorded in the repository's development notes or commit history. Do not include secrets or sensitive command output.
