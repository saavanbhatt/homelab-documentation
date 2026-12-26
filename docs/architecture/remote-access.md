# Remote access

## Overview

Tailscale provides private remote access to the homelab. A dedicated Linux container acts as a subnet router, advertising the private home subnet to the tailnet.

This allows approved devices to reach services on the home LAN without exposing those services through router port forwarding.

## Components

- Tailscale account with multi-factor authentication enabled at the identity provider.
- Dedicated subnet-router container.
- Advertised and approved home subnet route.
- Device approval enabled for newly added devices.
- Split DNS configured for the private homelab domain, using both Pi-hole resolvers.

## Access model

Only devices authenticated into the tailnet and approved under the device policy should be able to use the remote route. Existing devices and newly enrolled devices are managed through the Tailscale administration console.

## Important distinction

Tailscale remote access is not the same as publishing a service to the public internet. The applications remain on the private network; Tailscale provides an authenticated path for enrolled devices.

## Operational checks

- Confirm the subnet route remains approved.
- Check that the subnet-router container is online.
- Test a private service name while connected from an external network.
- Confirm DNS resolution works over the tailnet.
- Review newly enrolled devices and remove devices that are no longer trusted.

Official reference: [Tailscale subnet routers](https://tailscale.com/kb/1019/subnets/).
