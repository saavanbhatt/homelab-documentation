---
description: Case study of the Homelab Operations Centre - a native dual-monitor GNOME lock-screen dashboard fed by a read-only Python collector.
---

<section class="hero" markdown>

<p class="hero__eyebrow">Project showcase &middot; infrastructure monitoring</p>

# Homelab Operations Centre

<p class="hero__lead">A live infrastructure dashboard built into the native Ubuntu GNOME lock screen. When the management workstation is locked, its two displays show the health of the whole homelab, and GNOME's own login stays in control.</p>

[See the architecture :material-arrow-right:](#architecture){ .md-button .md-button--primary }
[Acceptance results](#development-and-acceptance){ .md-button }
[Limitations](#limitations-and-next-steps){ .md-button }

<div class="stats">
  <div><b>13</b><span>hosts and services watched</span></div>
  <div><b>2</b><span>displays, each with its own layout</span></div>
  <div><b>125</b><span>automated collector tests passed</span></div>
  <div><b>0</b><span>workstation listening ports added</span></div>
</div>

</section>

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Release</dt><dd>v1.1.0, 31 December 2026</dd></div>
  <div><dt>Runs on</dt><dd>Ubuntu Desktop 26.04, GNOME Shell 50, Wayland</dd></div>
  <div><dt>Built with</dt><dd>Python, GJS and systemd</dd></div>
</dl>

## Objectives

- Provide an at-a-glance view of infrastructure health across two displays.
- Distinguish actual outages from unavailable or stale monitoring data.
- Identify root incidents rather than generate duplicate dependent alerts.
- Preserve native authentication, suspend and resume behaviour.
- Keep monitoring credentials outside the graphical extension.

## Architecture

The project is split into two parts that share nothing but one local file. The **collector** talks to the infrastructure and holds the credentials. The **extension** draws the dashboard and has neither network access code nor credentials.

<div class="diagram" markdown>

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 6, "bottom": 16}, "htmlLabels": true}}}%%
flowchart TB
    subgraph Sources["Homelab infrastructure"]
        KUMA["Uptime Kuma<br/>metrics"]
        PVE["Proxmox VE<br/>API"]
        PI["Pi-hole<br/>API"]
        NET["Hosts, DNS and<br/>applications"]
    end
    ALERT["Independent alerting<br/>Pushover and Helpdesk"]
    subgraph WS["Workstation"]
        COL["Python collector<br/>systemd user service<br/>encrypted credentials"]:::core
        FEED[("Status feed<br/>validated local JSON")]:::core
        EXT["GNOME Shell extension<br/>native lock screen"]:::core
        WIDE["Ultrawide display<br/>detailed dashboard"]
        LAP["Laptop display<br/>compact dashboard"]
    end
    KUMA -- "alerts" --> ALERT
    KUMA --> COL
    PVE -- "verified TLS" --> COL
    PI --> COL
    NET -. "direct checks" .-> COL
    COL -- "validates, then replaces" --> FEED
    FEED -- "read by" --> EXT
    EXT --> WIDE
    EXT --> LAP
    classDef grp fill:none,stroke:#6b7a8c
    classDef core stroke:#6cb6ff,stroke-width:2px
    class Sources,WS grp
```

</div>

Arrows show the direction in which data flows. "Workstation" is the Ubuntu management workstation. Solid lines into the collector are authenticated and use verified TLS; the dotted line is direct connectivity checks. Blue outline: the path from collector to lock screen. Alerting does not pass through the workstation.
{ .diagram-note }

<div class="grid cards compact thirds" markdown>

-   :material-database-sync-outline: **Collector**

    An unprivileged systemd user service. It polls the infrastructure APIs, makes direct connectivity checks, works out incidents and validates the result.

-   :material-file-check-outline: **Status feed**

    A versioned local JSON file, replaced in one step so a half-written state is never read. It separates data collection from rendering.

-   :material-monitor-lock: **Extension**

    Written in GJS with native Shell actors. It makes no network requests, holds no API credentials and stays beneath GNOME's own login.

</div>

The two displays do different jobs. The ultrawide shows full detail, including resource trends. The laptop display puts the clock, health summary, incidents and recent events first.

!!! info "Why there are no screenshots"
    The live dashboard shows private host and service names, so this page describes it in words and diagrams instead.

## Monitoring capabilities

| Area | Measurements and status |
|---|---|
| Virtualisation | Host availability, CPU, memory, storage, uptime and guest state |
| DNS | Resolver availability, query totals and blocking statistics |
| Applications | Availability, response times and uptime where supplied by monitoring |
| Network | Local connectivity, gateway and resolver checks |
| Protection | Guest backup coverage and database monitoring gaps |
| Operations | Active incidents, recent events and maintenance windows |

The deployed inventory contains 13 hosts and services, with additional connectivity checks. Backup protection is reported separately from operational availability: a running system is not necessarily a protected system.

## Incident management

A failed check is not yet an incident. The collector first confirms the failure, then looks for its likely cause, so one failed host appears as one incident rather than one for every service on it.

<div class="diagram" markdown>

```mermaid
flowchart TB
    A(["A check fails"]) --> B["Can the workstation<br/>still see the network?"]
    B -- "no" --> U["Shown as unknown,<br/>in grey"]
    B -- "yes" --> C["Confirmed by<br/>repeated checks?"]
    C -- "not yet" --> W["Checked again"]
    C -- "yes" --> D["Inside a<br/>maintenance window?"]
    D -- "yes" --> M["Shown as maintenance,<br/>no incident"]
    D -- "no" --> R["Does something it<br/>depends on also fail?"]
    R -- "yes" --> G["Grouped under the<br/>root incident"]:::core
    R -- "no" --> I["Incident opened"]:::core
    classDef core stroke:#6cb6ff,stroke-width:2px
```

</div>

Simplified view of how the collector decides. Blue outline: the failure is part of an incident. An incident closes once recovery has been confirmed too.
{ .diagram-note }

- **Unknown is never shown as healthy.** Missing or expired data turns grey, including when the collector itself stops.
- **Losing sight is not an outage.** Network loss and settling after resume are handled separately from infrastructure failures.
- **Alerting stays independent.** Uptime Kuma remains the notification system. The Operations Centre complements it and does not replace mobile alerts or automated [Helpdesk tickets](../services/helpdesk.md).

## Security design

| Control | How it is applied |
|---|---|
| Least privilege | Dedicated read-only Proxmox API permissions. Pi-hole application credentials have elevated privileges disabled, but are not guaranteed to be strictly read-only. |
| Encrypted transport | Verified TLS for all authenticated integrations, with a restricted internal metrics proxy for Uptime Kuma |
| Protected secrets | Encrypted systemd credentials and private local configuration, available to the collector only |
| Safe local data | Restricted status-file permissions, and validation before publication |
| Small attack surface | No additional listening port and no root privileges for the collector or extension |
| Native authentication | GNOME's own lock-screen login remains in control |

The public documentation excludes private addresses, credentials, configuration files and source repository details.

## Development and acceptance

<ol class="phases">
  <li><strong>Native prototype</strong>A minimal lock-screen extension that left GNOME authentication untouched.</li>
  <li><strong>Status-feed specification</strong>A versioned contract between data collection and display.</li>
  <li><strong>Mock scenarios</strong>Outages, stale data and maintenance, shown with example data before any live connection.</li>
  <li><strong>Visual refinement</strong>Separate layouts for the ultrawide and laptop displays.</li>
  <li><strong>Live integrations</strong>Proxmox, Pi-hole, Uptime Kuma and direct checks.</li>
  <li><strong>Corrective revision</strong>HTTPS connection lifecycle failures in the collector, fixed before deployment.</li>
  <li><strong>Operational acceptance</strong>Tested on the physical workstation against the live homelab, then released as v1.1.0.</li>
</ol>

### Acceptance results

<div class="status-key">
  <span class="item"><span class="status">Passed</span> confirmed on the live system</span>
  <span class="item"><span class="status status--dev">Simulated</span> tested in simulation only</span>
  <span class="item"><span class="status status--verify">Not verified</span> no evidence yet</span>
</div>

| Validation | Result | Evidence |
|---|---|---|
| Automated collector tests | <span class="status">Passed</span> | 125 passed on the management workstation |
| Physical displays and authentication | <span class="status">Passed</span> | Deployed dual-monitor configuration |
| Overnight suspend and resume | <span class="status">Passed</span> | Monitoring recovered after waking |
| Workstation reboot and collector restart | <span class="status">Passed</span> | Collector running again afterwards |
| Network disconnect and recovery | <span class="status">Passed</span> | Loss detected, then recovered |
| Controlled application outage and recovery | <span class="status">Passed</span> | Including the existing alert and ticket integration |
| Maintenance mode | <span class="status">Passed</span> | Maintenance window started and ended |
| Application host reboot | <span class="status">Passed</span> | Service recovery and access restrictions confirmed afterwards |
| Release review | <span class="status">Completed</span> | Targeted repository security review and owner approval |
| Collector rollback | <span class="status status--dev">Simulated</span> | Not yet performed on the workstation |
| Exposure during host startup | <span class="status status--verify">Not verified</span> | Not independently tested |
| Long-term memory behaviour | <span class="status status--verify">Not verified</span> | Needs continued observation |

### Release

The release was managed using feature branches, a development branch, a production merge, an annotated version tag and release notes. This first stable operational release was approved and published privately on 31 December 2026.

| Component | Release version |
|---|---|
| GNOME extension | 1.1.0 |
| Python collector | 1.0.1 |
| Status feed | Revision 3 |

## Limitations and next steps

!!! warning "Operational boundaries"
    The dashboard was validated on one Ubuntu 26.04 workstation running GNOME Shell 50 on Wayland. Future GNOME versions require compatibility testing. The collector does not monitor while the workstation is suspended; independent server-side notifications remain essential.

| Limitation | What it means | Next step |
|---|---|---|
| Guest backup coverage is not yet configured | The dashboard reports this gap rather than resolving it | [Configure and test backup coverage](../roadmap/index.md#planned-or-in-progress) |
| Pi-hole certificates need manual renewal | Maintenance is required until a suitable certificate lifecycle is implemented | [Plan the certificate lifecycle](../roadmap/index.md#planned-or-in-progress) |
| Collector rollback was tested in simulation | It has not been proven on the workstation | Confirm it when a rollback is needed |
| Long-term memory behaviour is not established | It requires continued observation | [Review it during maintenance](maintenance.md#operations-centre-checks) |
| Startup exposure was not tested | Firewall restrictions were verified after a reboot, but not during startup | Test it independently |
| The security review was targeted | It was not an exhaustive security audit | Repeat it for significant changes |

**Related:** [Monitoring and alerting](monitoring.md) &middot; [Security practices](security.md) &middot; [Maintenance](maintenance.md) &middot; [Technical decisions](../development/decisions.md) &middot; [Project roadmap](../roadmap/index.md)
{ .related }
