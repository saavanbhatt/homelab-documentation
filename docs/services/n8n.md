---
description: n8n runs private workflow automation for scheduled homelab reporting and failure notifications.
---

# n8n

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Category</dt><dd>Automation</dd></div>
  <div><dt>Runs on</dt><dd>Docker Compose, on the application server</dd></div>
  <div><dt>Project</dt><dd><a href="https://n8n.io/">n8n</a></dd></div>
</dl>

## Purpose

n8n is a workflow automation platform used to connect homelab services, collect operational information and deliver notifications. It is self-hosted rather than relying on a public n8n cloud instance.

## Deployment and access

n8n runs as a Docker Compose project on the application server. The deployment includes the n8n application and its task-runner sidecar.

The application is reached through the internal reverse proxy. Its application port is not published directly on the Docker host. Docker networking allows selected internal services, including Homarr, to reach n8n where required.

The instance is intended for private access. The owner account has two-factor authentication enabled, and no additional user accounts are configured.

## Workflows

### Daily Homelab Health Report

A scheduled workflow runs daily at 08:00 using the Europe/London timezone. It gathers operational information from:

- Both Proxmox hosts.
- Both Pi-hole DNS instances, including status and version information.
- Uptime Kuma's Prometheus metrics endpoint.

The workflow processes the collected data into an overall health summary and an HTML email delivered through Gmail SMTP. The initial scheduled delivery was received successfully.

### n8n Failure Notifications

A separate error workflow handles workflow execution failures. It uses an Error Trigger, formats a failure alert, and sends notifications through:

- Gmail email.
- Pushover mobile notifications.

The failure-notification workflow has been manually executed and both notification channels have been tested. It is selected as the error workflow for the Daily Homelab Health Report.

## Homarr integration

Homarr includes an n8n application tile. Its availability check uses n8n's health endpoint over the shared Docker proxy network, rather than relying only on the browser-facing URL. This allows Homarr to report the application as healthy when the endpoint responds successfully.

## Security and operations

- Keep the n8n encryption key, runner credentials, SMTP credentials and Pushover credentials in protected configuration, never in Git.
- Do not publish workflow exports without checking them for embedded credentials, headers, tokens and private endpoints.
- Keep n8n accessible only through the intended private network and reverse-proxy path.
- Review workflow execution history after changes.
- Test both successful runs and failure-notification behaviour after significant updates.
- Back up n8n's persistent application data and document a restore process before relying on it for critical automation.

!!! warning "Workflow exports can contain secrets"
    n8n workflows may include credential references, authentication headers, API tokens or other sensitive values. Treat exports and execution data as private until they have been reviewed and sanitised.

Official project: [n8n](https://n8n.io/).

**Related:** [Docker environment](../infrastructure/docker.md) &middot; [Homarr](homarr.md) &middot; [Monitoring and alerting](../operations/monitoring.md) &middot; [Security practices](../operations/security.md)
{ .related }
