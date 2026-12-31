---
description: A starting-point troubleshooting guide for unavailable services, name resolution, remote access, the Operations Centre and helpdesk automation.
---

# Troubleshooting

## A service is unavailable

<div class="diagram" markdown>

```mermaid
flowchart TD
    A["Service unavailable"] --> B["Check the Uptime Kuma monitor"]
    B --> C{"Host or VM running<br/>in Proxmox?"}
    C -- "No" --> C1["Start it and review<br/>why it stopped"]
    C -- "Yes" --> D{"Application process or<br/>container healthy?"}
    D -- "No" --> D1["Review recent application logs"]
    D -- "Yes" --> E{"Does the local name<br/>resolve?"}
    E -- "No" --> E1["Check DNS resolution"]
    E -- "Yes" --> F["Check reverse-proxy routing"]
```

</div>

1. Check the relevant Uptime Kuma monitor.
2. Confirm the host or VM is running in Proxmox.
3. Check whether the application process or container is healthy.
4. Review recent application logs.
5. Check DNS resolution if the service is normally accessed by a local name.
6. Check reverse-proxy routing if the backend is healthy but the friendly URL fails.

## n8n workflow fails

- Open the workflow's execution history and identify the failed node.
- Check whether the upstream service is available before changing the workflow.
- Review credential status in n8n without copying credential values into notes or screenshots.
- If the workflow uses an API or webhook, check the relevant service logs and response status.
- Confirm that the configured error workflow is active and that its email and Pushover notification steps still work.

Do not publish execution data or workflow exports until they have been checked for credentials, tokens, private endpoints and personal data.

## By symptom

=== "Name does not resolve"

    - Confirm the client is using the intended DNS configuration.
    - Check the local DNS record on the primary Pi-hole.
    - Confirm the record has synchronised to the secondary Pi-hole.
    - If remote, confirm Tailscale is connected and split DNS is active.

    Test each resolver independently. The placeholders below stand for a resolver and a service name:

    ```bash
    nslookup <service-name> <resolver>
    ```

=== "Remote access is unavailable"

    - Confirm the client is connected to Tailscale.
    - Check the subnet-router device is online.
    - Confirm the subnet route is approved.
    - Check the relevant DNS configuration.
    - Test reachability separately from name resolution.

=== "Operations Centre shows grey"

    Grey means unknown, not failed.

    - Confirm the workstation itself is connected to the home network.
    - Check that the collector service is running and the status feed is recent.
    - Allow a moment for monitoring to settle after the workstation resumes.
    - If one source is affected, check its certificate and credentials.
    - Use Uptime Kuma to confirm the actual state of the service.

=== "Helpdesk automation misbehaves"

    - Check the relevant Uptime Kuma monitor history.
    - Review webhook delivery and application logs.
    - Confirm that outage and recovery events are both being processed.
    - Avoid exposing webhook URLs or secret values in screenshots or logs.

!!! tip "Separate the two questions"
    Name resolution and network reachability fail in different ways. Testing a service by its name and then by its address, where you are permitted to, quickly shows which of the two is broken.

This guide is a starting point. Add verified, service-specific recovery steps as operational experience grows.

**Related:** [Monitoring and alerting](monitoring.md) &middot; [Operations Centre](operations-centre.md) &middot; [n8n](../services/n8n.md) &middot; [DNS design](../architecture/dns-design.md) &middot; [Remote access](../architecture/remote-access.md) &middot; [Nginx Proxy Manager](../services/nginx-proxy-manager.md)
{ .related }
