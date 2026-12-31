---
description: Pi-hole provides DNS filtering and local DNS records across two Debian LXC instances.
---

# Pi-hole

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Category</dt><dd>Network and DNS</dd></div>
  <div><dt>Runs on</dt><dd>Debian LXC, two instances, under Proxmox VE</dd></div>
  <div><dt>Project</dt><dd><a href="https://docs.pi-hole.net/">Pi-hole documentation</a></dd></div>
</dl>

## Purpose

Pi-hole provides DNS-based filtering and local DNS records for the homelab. Two instances are deployed to provide an additional resolver endpoint and reduce reliance on a single DNS server.

## Deployment

Both instances run as lightweight Debian Linux containers under Proxmox VE.

The router remains responsible for DHCP. Pi-hole is used for DNS rather than acting as the household DHCP server.

## Upstream DNS

The instances use a filtered upstream DNS configuration. The precise resolver settings are kept in private operational notes because they may change over time.

## Synchronisation

[Nebula Sync](nebula-sync.md) synchronises selected local DNS and filtering configuration between the two Pi-hole instances.

## Monitoring

The [Operations Centre](../operations/operations-centre.md) reads query totals and blocking statistics from both instances over verified TLS. The Pi-hole certificates it relies on need manual renewal until a suitable certificate lifecycle is in place.

## Operations

- Check both dashboards after planned changes.
- Confirm local DNS records are consistent.
- Review query activity when troubleshooting name resolution.
- Keep administrative credentials private.
- Test both resolvers independently during maintenance.

Official reference: [Pi-hole documentation](https://docs.pi-hole.net/).

**Related:** [DNS design](../architecture/dns-design.md) &middot; [Nebula Sync](nebula-sync.md) &middot; [Troubleshooting name resolution](../operations/troubleshooting.md)
{ .related }
