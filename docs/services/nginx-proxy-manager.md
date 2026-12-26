# Nginx Proxy Manager

**Category:** Application access  
**Status:** Operational

## Purpose

Nginx Proxy Manager provides a graphical interface for managing reverse-proxy hosts. It gives selected internal web applications convenient names while keeping their backend services on the private network.

## Deployment

Nginx Proxy Manager runs as a Docker service on the application server.

Selected internal hostnames are resolved by Pi-hole and routed by Nginx Proxy Manager to their respective application backends.

## Current use

The reverse proxy is used for selected household-facing and administrative web applications, including the helpdesk, monitoring interface, media server and proxy-manager interface.

Exact hostnames, backend addresses and proxy rules are intentionally omitted.

## Security notes

- The proxy is intended for private-network use.
- No router port forwarding is configured for these services.
- Do not publish proxy configuration exports containing internal addresses or credentials.
- HTTPS and certificate management are not currently part of the deployed design.

Official project: [Nginx Proxy Manager](https://nginxproxymanager.com/).
