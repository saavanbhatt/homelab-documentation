---
description: How Uptime Kuma, Pushover and Homelab Helpdesk work together to detect, alert on and track outages.
---

# Monitoring and alerting

## Monitoring approach

| Layer | Purpose | Sends alerts | State |
|---|---|---|---|
| [Uptime Kuma](../services/uptime-kuma.md) | Continuous availability checks | Pushover and Helpdesk tickets | <span class="status">Operational</span> |
| [n8n](../services/n8n.md) | Scheduled daily health report | Email, and Pushover if a workflow fails | <span class="status">Operational</span> |
| [Operations Centre](operations-centre.md) | Live view on the management workstation | None, display only | <span class="status">Operational</span> |

Uptime Kuma checks important infrastructure hosts and web applications. This provides visibility of availability and helps identify service interruptions.

## Alerting

Pushover sends mobile notifications for service outages and recoveries.

The monitoring system is also integrated with Homelab Helpdesk so relevant outages can be tracked as tickets. n8n provides a separate automation layer for scheduled health reporting and workflow-failure notifications.

## Automated health reporting

n8n runs a daily workflow at 08:00 (Europe/London). It collects information from the Proxmox hosts, Pi-hole instances and Uptime Kuma metrics, then sends an HTML health report by email.

This report complements Uptime Kuma: the report provides a scheduled summary of several systems, while Uptime Kuma continues to provide ongoing availability checks and outage/recovery alerts.

## Workflow failure notifications

A separate n8n error workflow sends an email and a Pushover notification when a workflow execution fails. It is configured as the error workflow for the Daily Homelab Health Report.

The notification workflow has been manually tested. Re-test it after changing its nodes, credentials or notification destinations.

## Event lifecycle

The intended event flow is:

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart TB
    subgraph Targets["Monitored"]
        H["Infrastructure hosts<br/>reachability"]
        W["Web applications<br/>HTTP availability"]
    end
    K["Uptime Kuma"]
    P["Pushover<br/>mobile notification"]
    HD["Homelab Helpdesk"]
    T["Ticket created, updated<br/>or resolved"]
    E["Administrator<br/>email notification"]
    H --> K
    W --> K
    K -- "outage and recovery" --> P
    K -- "webhook events" --> HD
    HD --> T --> E
    classDef grp fill:none,stroke:#6b7a8c
    class Targets grp
```

</div>

=== "Outage"

    1. A monitor detects an outage.
    2. Uptime Kuma sends a service-down alert through Pushover.
    3. A ticket is created in Homelab Helpdesk, or an existing one is updated.

=== "Recovery"

    1. A monitor detects recovery.
    2. A recovery notification is sent.
    3. The related ticket is resolved.

The integration has been tested for normal outage and recovery behaviour, duplicate prevention and multiple simultaneous events. The step-by-step ticket lifecycle is shown in the [Homelab Helpdesk](../services/helpdesk.md) page.

## Operational checks

- [ ] Review monitor history when investigating incidents.
- [ ] Confirm notification delivery after changing settings.
- [ ] Test recovery events as well as outage events.
- [ ] Check that test events do not create unintended tickets.

## Local operations dashboard

The [Operations Centre](operations-centre.md) combines direct probes, Proxmox and Pi-hole API data and Uptime Kuma metrics into a local status feed. It shows live incidents, resource trends and maintenance state on the native lock screen.

It sends no notifications and creates no tickets. Uptime Kuma does both independently, so alerts continue when the workstation is suspended or unavailable.

**Related:** [Uptime Kuma](../services/uptime-kuma.md) &middot; [Operations Centre](operations-centre.md) &middot; [Homelab Helpdesk](../services/helpdesk.md) &middot; [n8n](../services/n8n.md) &middot; [Troubleshooting](troubleshooting.md)
{ .related }
