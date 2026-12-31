---
description: How the homelab is kept running - backups, monitoring, the Operations Centre, maintenance, security practice and troubleshooting.
---

# Operations

This section describes how the homelab is kept running: how problems are detected, how changes are made safely, how data is protected, and where to start when something stops working.

## Where to start

| If you need to... | Go to | State |
|---|---|---|
| Understand how outages are detected and reported | [Monitoring and alerting](monitoring.md) | <span class="status">Operational</span> |
| See live infrastructure health on the lock screen | [Operations Centre](operations-centre.md) | <span class="status">Operational</span> |
| Work out why a service, name or remote connection is failing | [Troubleshooting](troubleshooting.md) | <span class="status">Operational</span> |
| Make a change without breaking DNS or remote access | [Maintenance](maintenance.md) | <span class="status">Operational</span> |
| Check what is backed up, and how recovery should work | [Backups and recovery](backups.md) | <span class="status">Operational</span> <span class="status status--planned">Restore test planned</span> |
| Review the access model and the rules for this public repository | [Security practices](security.md) | <span class="status">Operational</span> |

## Operating principles

- **Detect first.** Uptime Kuma watches hosts and web applications, and Pushover delivers outage and recovery alerts to a phone.
- **See the whole picture.** The Operations Centre shows live health, incidents and gaps in protection while the management workstation is awake.
- **Track outages as tickets.** Monitoring events are turned into helpdesk tickets, so an incident has a record rather than only a notification.
- **Change one thing at a time.** Verify the service after each change and update the documentation if behaviour changed.
- **Back up, then prove it.** A backup only counts once a restore has been shown to work.
- **Keep it private.** Management interfaces stay on the private network, and remote access uses authenticated Tailscale rather than port forwarding.

## How an incident flows

<div class="diagram" markdown>

```mermaid
flowchart LR
    A["Monitor detects<br/>an outage"] --> B["Pushover alert<br/>to phone"]
    A --> C["Helpdesk ticket<br/>created"]
    B --> D["Investigate<br/>and fix"]
    C --> D
    D --> E["Recovery detected"]
    E --> F["Recovery notice,<br/>ticket resolved"]
```

</div>

This path is driven by Uptime Kuma and does not depend on the Operations Centre. The detailed lifecycle is described in [monitoring and alerting](monitoring.md).
{ .diagram-note }
