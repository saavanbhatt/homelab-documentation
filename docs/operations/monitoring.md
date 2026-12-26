---
description: How Uptime Kuma, Pushover and Homelab Helpdesk work together to detect, alert on and track outages.
---

# Monitoring and alerting

## Monitoring approach

Uptime Kuma checks important infrastructure hosts and web applications. This provides visibility of availability and helps identify service interruptions.

## Alerting

Pushover sends mobile notifications for service outages and recoveries.

The monitoring system is also integrated with Homelab Helpdesk so relevant outages can be tracked as tickets.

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

**Related:** [Uptime Kuma](../services/uptime-kuma.md) &middot; [Homelab Helpdesk](../services/helpdesk.md) &middot; [Troubleshooting](troubleshooting.md)
{ .related }
