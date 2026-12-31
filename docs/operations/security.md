---
description: Access model, secrets handling, network exposure and the review checklist for this public repository.
---

# Security practices

## Controls at a glance

| Control | Detail | State |
|---|---|---|
| No public inbound exposure | No router port forwarding for the homelab services | <span class="status">Operational</span> |
| Authenticated remote access | Tailscale, with multi-factor authentication at the identity provider | <span class="status">Operational</span> |
| Device approval | New tailnet devices must be approved | <span class="status">Operational</span> |
| Secrets kept out of Git | Protected environment files, never committed | <span class="status">Operational</span> |
| Encrypted monitoring credentials | systemd credentials, used only by the Operations Centre collector | <span class="status">Operational</span> |
| Verified TLS for authenticated monitoring | Operations Centre connections to Proxmox, Pi-hole and Uptime Kuma metrics | <span class="status">Operational</span> |
| Encrypted internal web traffic | HTTPS for applications behind the reverse proxy | Not deployed (not part of the current design) |

## Access

- Keep services on the private network unless there is a clear reason otherwise.
- Use Tailscale for authenticated remote access.
- Enable multi-factor authentication on the identity provider.
- Keep device approval enabled for new tailnet devices.
- Restrict administrative access to trusted devices.

## Secrets

Never commit:

- Passwords or password hashes.
- API tokens, webhook secrets or Pushover credentials.
- Encryption keys or signing keys.
- `.env` files or secret-bearing configuration exports.
- Database dumps or private user data.

Use local protected files or an appropriate secrets-management mechanism for credentials.

## Network exposure

The homelab is designed to avoid public inbound exposure. Do not add router port forwarding or publish management interfaces without reviewing the security implications.

## Known limitations

<div class="admonition info" markdown>
<p class="admonition-title">Stated plainly</p>

- Web traffic between devices on the home network and the reverse proxy is not encrypted, because HTTPS is not currently part of that design. The Operations Centre integrations are the exception and use verified TLS. Access control relies on the private network and on each application's own login.
- Helpdesk database backups are held locally, on the same host, until copies on separate storage are in place.
- Backup coverage for the VMs and containers is not configured yet.
- A successful Helpdesk database backup has not yet been proven by a full restore test.

</div>

## Public repository review

Before every public push:

1. Review changed files.
2. Search for likely secret patterns.
3. Check screenshots for private details.
4. Check diagrams for internal addresses and hostnames.
5. Confirm that examples are illustrative.
6. Remember that deleting a secret in a later commit does not remove it from Git history.

## Operations Centre

The [Operations Centre](operations-centre.md#security-design) keeps its encrypted credentials in the collector, away from the graphical extension. It verifies TLS and uses read-only Proxmox permissions.

- Pi-hole application permissions are restricted, but not strictly read-only.
- An internal metrics proxy restricts access to the management workstation. These restrictions were verified after a reboot, but transient exposure during startup has not been tested.
- The repository review before the release was targeted, not an exhaustive security audit.

**Related:** [Operations Centre](operations-centre.md) &middot; [Remote access](../architecture/remote-access.md) &middot; [Network design](../architecture/network-design.md) &middot; [Backups and recovery](backups.md)
{ .related }
