---
description: Nebula Sync keeps selected configuration aligned between the primary and secondary Pi-hole instances.
---

# Nebula Sync

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Category</dt><dd>DNS infrastructure</dd></div>
  <div><dt>Runs on</dt><dd>Docker, on the application server</dd></div>
  <div><dt>Project</dt><dd><a href="https://github.com/lovelaze/nebula-sync">Nebula Sync on GitHub</a></dd></div>
</dl>

## Purpose

Nebula Sync synchronises selected configuration between the primary and secondary Pi-hole instances.

This reduces the need to repeat every local DNS or filtering change manually.

## Deployment

Nebula Sync runs as a Docker service on the application server. It is configured using environment variables stored in a protected environment file.

!!! danger "Keep the environment file private"
    The environment file and credentials must never be committed to this public repository.

## Synchronised configuration

The current configuration includes selected local DNS records and selected gravity-related lists and groups. The synchronisation scope is intentionally selective rather than an unrestricted full configuration sync.

## Operations

- Check the service logs after changing synchronisation settings.
- Confirm the expected records appear on both Pi-hole instances.
- Avoid sharing logs or configuration exports if they contain credentials.
- Keep the environment file readable only by authorised administrators.

Official project: [Nebula Sync on GitHub](https://github.com/lovelaze/nebula-sync).

**Related:** [DNS design](../architecture/dns-design.md) &middot; [Pi-hole](pihole.md) &middot; [Docker environment](../infrastructure/docker.md)
{ .related }
