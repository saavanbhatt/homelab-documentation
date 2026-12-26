# Network design

## Overview

The homelab operates on a private home LAN connected through a network switch and home router. Infrastructure systems use reserved addresses so that core services can be reached consistently.

IPv6 is not currently used in this environment.

## Design principles

- Keep infrastructure addresses separate from the router's dynamic DHCP allocation range.
- Use local DNS names for convenient access to household services.
- Avoid unnecessary inbound internet exposure.
- Use Tailscale for authenticated remote access rather than router port forwarding.
- Keep management interfaces accessible only from trusted networks or approved remote devices.

## Service access

Local applications are reached using friendly internal names. A reverse proxy directs selected web requests to the appropriate backend service.

The exact internal domain, addresses, hostnames and proxy mappings are deliberately not included in this public document.

## Security boundary

This public site describes the design at a high level. Exact firewall rules, router settings, internal addressing and management endpoints belong in private documentation.
