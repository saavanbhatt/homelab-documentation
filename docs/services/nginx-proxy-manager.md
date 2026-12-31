---
description: Nginx Proxy Manager gives internal web applications friendly names while their backends stay on the private network.
---

# Nginx Proxy Manager

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Category</dt><dd>Application access</dd></div>
  <div><dt>Runs on</dt><dd>Docker, on the application server</dd></div>
  <div><dt>Project</dt><dd><a href="https://nginxproxymanager.com/">Nginx Proxy Manager</a></dd></div>
</dl>

## Purpose

Nginx Proxy Manager provides a graphical interface for managing reverse-proxy hosts. It gives selected internal web applications convenient names while keeping their backend services on the private network.

## Deployment

Nginx Proxy Manager runs as a Docker service on the application server.

Selected internal hostnames are resolved by Pi-hole and routed by Nginx Proxy Manager to their respective application backends.

<div class="diagram" markdown>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client device
    participant D as Pi-hole
    participant N as Nginx Proxy Manager
    participant A as Internal web application
    C->>D: Look up the friendly name
    D-->>C: Address of the proxy
    C->>N: Web request for that name
    N->>A: Forward to the matching backend
    A-->>N: Response
    N-->>C: Response
```

</div>

The proxy chooses the backend from the name in the request, so one address can serve many applications.
{ .diagram-note }

## Current use

The reverse proxy is used for selected household-facing and administrative web applications, including the helpdesk, monitoring interface, media server and proxy-manager interface.

Exact hostnames, backend addresses and proxy rules are intentionally omitted.

## Security notes

- The proxy is intended for private-network use.
- No router port forwarding is configured for these services.
- Do not publish proxy configuration exports containing internal addresses or credentials.

!!! info "HTTPS is not part of the deployed design"
    HTTPS and certificate management are not currently part of the deployed design. Traffic between devices on the home network and the proxy is therefore unencrypted HTTP; the services are protected by staying on the private network and by their own logins. The [Operations Centre](../operations/operations-centre.md#security-design) does not use this path: its authenticated integrations use verified TLS.

Official project: [Nginx Proxy Manager](https://nginxproxymanager.com/).

**Related:** [Network design](../architecture/network-design.md) &middot; [Pi-hole](pihole.md) &middot; [Docker environment](../infrastructure/docker.md)
{ .related }
