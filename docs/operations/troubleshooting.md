# Troubleshooting

## A service is unavailable

1. Check the relevant Uptime Kuma monitor.
2. Confirm the host or VM is running in Proxmox.
3. Check whether the application process or container is healthy.
4. Review recent application logs.
5. Check DNS resolution if the service is normally accessed by a local name.
6. Check reverse-proxy routing if the backend is healthy but the friendly URL fails.

## A local service name does not resolve

- Confirm the client is using the intended DNS configuration.
- Check the local DNS record on the primary Pi-hole.
- Confirm the record has synchronised to the secondary Pi-hole.
- If remote, confirm Tailscale is connected and split DNS is active.

## Remote access is unavailable

- Confirm the client is connected to Tailscale.
- Check the subnet-router device is online.
- Confirm the subnet route is approved.
- Check the relevant DNS configuration.
- Test reachability separately from name resolution.

## Helpdesk automation does not behave as expected

- Check the relevant Uptime Kuma monitor history.
- Review webhook delivery and application logs.
- Confirm that outage and recovery events are both being processed.
- Avoid exposing webhook URLs or secret values in screenshots or logs.

This guide is a starting point. Add verified, service-specific recovery steps as operational experience grows.
