# Monitoring and alerting

## Monitoring approach

Uptime Kuma checks important infrastructure hosts and web applications. This provides visibility of availability and helps identify service interruptions.

## Alerting

Pushover sends mobile notifications for service outages and recoveries.

The monitoring system is also integrated with Homelab Helpdesk so relevant outages can be tracked as tickets.

## Event lifecycle

The intended event flow is:

```mermaid
flowchart TD
    A[Monitor detects outage] --> B[Send alert]
    B --> C[Create or update helpdesk ticket]
    D[Monitor detects recovery] --> E[Send recovery notification]
    E --> F[Resolve related ticket]
```

The integration has been tested for normal outage and recovery behaviour, duplicate prevention and multiple simultaneous events.

## Operational checks

- Review monitor history when investigating incidents.
- Confirm notification delivery after changing settings.
- Test recovery events as well as outage events.
- Check that test events do not create unintended tickets.
