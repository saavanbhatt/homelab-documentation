# Docker environment

## Purpose

Docker Compose is used to deploy and manage several application services on a dedicated Ubuntu Server virtual machine.

This keeps application deployment separate from the Proxmox management layer and allows related services to be maintained through individual Compose projects.

## Current services

The Docker environment hosts services including:

- Nginx Proxy Manager
- Homelab Helpdesk and its database
- Uptime Kuma
- Homarr
- Nebula Sync

Jellyfin is intentionally installed natively on a separate virtual machine.

## Operational practices

- Keep each application in its own organised project directory.
- Store secrets in protected environment files, not in Git.
- Use persistent volumes for application data.
- Review changes before applying Compose updates.
- Check logs and service health after upgrades.
- Back up persistent data and test restoration.

Do not publish complete Compose output if it includes passwords, tokens, internal addresses or other sensitive values.
