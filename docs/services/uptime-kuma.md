---
description: Uptime Kuma monitors homelab hosts and web applications, sends Pushover alerts and raises helpdesk tickets.
---

# Uptime Kuma

<dl class="svc-meta">
  <div><dt>Status</dt><dd><span class="status">Operational</span></dd></div>
  <div><dt>Category</dt><dd>Monitoring</dd></div>
  <div><dt>Runs on</dt><dd>Docker, on the application server</dd></div>
  <div><dt>Project</dt><dd><a href="https://github.com/louislam/uptime-kuma">Uptime Kuma</a></dd></div>
</dl>

## Purpose

Uptime Kuma monitors the availability of important homelab hosts and web applications. It provides a dashboard showing service status and historical availability.

## Deployment

Uptime Kuma runs as a Docker service on the application server with persistent application data.

## Monitoring

The monitoring configuration includes checks for infrastructure hosts and important web services. Both host reachability and HTTP availability are monitored where appropriate.

## Notifications

Pushover is configured to deliver outage and recovery notifications to a mobile device.

The notification setup distinguishes service-down alerts from recovery messages.

## Helpdesk integration

Uptime Kuma sends events to [Homelab Helpdesk](helpdesk.md). The integration supports ticket creation, updates and resolution as services move through outage and recovery states. The full workflow is shown in [monitoring and alerting](../operations/monitoring.md).

## Metrics consumers

Two other tools read Uptime Kuma's metrics: the daily [n8n](n8n.md) health report and the [Operations Centre](../operations/operations-centre.md). The Operations Centre connects through a restricted internal metrics proxy with verified TLS. Neither replaces Uptime Kuma's own notifications.

## Operational checks

- [ ] Confirm monitors are enabled and reporting.
- [ ] Review notification delivery after changing credentials.
- [ ] Check webhook behaviour after upgrades.
- [ ] Avoid treating a dashboard status indicator as proof of the underlying host's complete health.

Official project: [Uptime Kuma](https://github.com/louislam/uptime-kuma).

**Related:** [Monitoring and alerting](../operations/monitoring.md) &middot; [Operations Centre](../operations/operations-centre.md) &middot; [Homelab Helpdesk](helpdesk.md) &middot; [Troubleshooting](../operations/troubleshooting.md)
{ .related }
