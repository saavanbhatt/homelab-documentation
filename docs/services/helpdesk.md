---
description: Homelab Helpdesk - a custom support-ticket application for household IT support, with Uptime Kuma outage automation.
---

# Homelab Helpdesk

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Category</dt><dd>Support and automation</dd></div>
  <div><dt>Runs on</dt><dd>Docker, on the application server</dd></div>
  <div><dt>Built with</dt><dd>FastAPI, PostgreSQL and React</dd></div>
</dl>

## Purpose

Homelab Helpdesk is a custom support-ticket application created for household IT support. It provides a simple way to submit and manage support requests.

The household-facing workflow is designed to be straightforward, while administrative functions are kept separate behind a login.

## Request workflow

<div class="diagram" markdown>

```mermaid
flowchart LR
    A["Household member<br/>submits a request"] --> B["Ticket created"]
    B --> C["Administrator<br/>notified by email"]
    C --> D["Administrator<br/>works the ticket"]
    D --> E["Ticket resolved"]
    D -. "if requested" .-> F["Requester<br/>receives updates"]
```

</div>

Requests come from people; the monitoring workflow below adds tickets raised by outages.
{ .diagram-note }

## Deployment

The application runs on the Docker application server and uses PostgreSQL for persistent ticket data.

Database backups are generated on a schedule and retained locally. Backup restoration should be tested periodically.

## Monitoring integration

Uptime Kuma is integrated with the helpdesk so service outages can create and update support tickets. The intended lifecycle is:

1. A monitored service becomes unavailable.
2. A ticket is created for the outage.
3. Further events update the existing ticket rather than creating unnecessary duplicates.
4. When the service recovers, the ticket is resolved.

The integration has been tested, including outage and recovery behaviour.

<div class="diagram" markdown>

```mermaid
sequenceDiagram
    autonumber
    participant S as Monitored service
    participant K as Uptime Kuma
    participant P as Pushover
    participant H as Homelab Helpdesk
    participant A as Administrator
    S--xK: Becomes unavailable
    K->>P: Outage notification
    K->>H: Outage event (webhook)
    H->>H: Create ticket
    H->>A: Email notification
    K->>H: Further events
    H->>H: Update the existing ticket, no duplicate
    S-->>K: Recovers
    K->>P: Recovery notification
    K->>H: Recovery event (webhook)
    H->>H: Resolve ticket
    H->>A: Email notification
```

</div>

Automated ticket lifecycle for an outage and its recovery.
{ .diagram-note }

## Email notifications

Administrator email notifications are configured for relevant ticket lifecycle events, including ticket creation, updates and resolution.

## Operational considerations

- Protect database credentials and application secrets.
- Keep database backups outside version control.
- Test restoration procedures.
- Review ticket automation after application or monitoring upgrades.
- Never publish real ticket data or personal information.

!!! info "What this page leaves out"
    This page intentionally does not document private endpoints, credentials, mail-server details or webhook secrets.

**Related:** [Uptime Kuma](uptime-kuma.md) &middot; [Monitoring and alerting](../operations/monitoring.md) &middot; [Backups and recovery](../operations/backups.md) &middot; [Docker environment](../infrastructure/docker.md)
{ .related }
