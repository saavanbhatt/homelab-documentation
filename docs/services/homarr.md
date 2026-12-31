---
description: Homarr is the central dashboard linking to homelab services and management interfaces.
---

# Homarr

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Category</dt><dd>Dashboard</dd></div>
  <div><dt>Runs on</dt><dd>Docker, on the application server</dd></div>
  <div><dt>Project</dt><dd><a href="https://homarr.dev/">Homarr</a></dd></div>
</dl>

## Purpose

Homarr provides a central dashboard for accessing homelab services and management interfaces.

The board is organised into categories so related services can be found quickly.

## Current use

The dashboard contains sections for infrastructure, network and DNS, monitoring, media, support and automation. Applications include the relevant Proxmox hosts, Pi-hole dashboards, Nginx Proxy Manager, Uptime Kuma, Jellyfin, Homelab Helpdesk and n8n.

## Homarr and the Operations Centre

Homarr is the place to open services from a browser. The [Operations Centre](../operations/operations-centre.md) is a separate, display-only view of live infrastructure health on the management workstation's lock screen.

## Availability checks

Application tiles can use health checks to show whether a service is responding. The n8n tile uses its health endpoint over the shared Docker proxy network. This checks the application directly from Homarr rather than relying on a browser-side URL.

The Homarr Compose deployment attaches the container to both its project network and the shared proxy network so it can reach selected proxy-connected services.

## Security

The dashboard is intended for private access. Do not publish screenshots that reveal private hostnames, addresses, account names or management details.

Official project: [Homarr](https://homarr.dev/).

**Related:** [Services overview](index.md) &middot; [Operations Centre](../operations/operations-centre.md) &middot; [n8n](n8n.md) &middot; [Docker environment](../infrastructure/docker.md)
{ .related }
