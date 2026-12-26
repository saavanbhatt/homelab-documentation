# Pi-hole

**Category:** Network and DNS  
**Status:** Operational

## Purpose

Pi-hole provides DNS-based filtering and local DNS records for the homelab. Two instances are deployed to provide an additional resolver endpoint and reduce reliance on a single DNS server.

## Deployment

Both instances run as lightweight Debian Linux containers under Proxmox VE.

The router remains responsible for DHCP. Pi-hole is used for DNS rather than acting as the household DHCP server.

## Upstream DNS

The instances use a filtered upstream DNS configuration. The precise resolver settings are kept in private operational notes because they may change over time.

## Synchronisation

Nebula Sync synchronises selected local DNS and filtering configuration between the two Pi-hole instances.

## Operations

- Check both dashboards after planned changes.
- Confirm local DNS records are consistent.
- Review query activity when troubleshooting name resolution.
- Keep administrative credentials private.
- Test both resolvers independently during maintenance.

Official reference: [Pi-hole documentation](https://docs.pi-hole.net/).
