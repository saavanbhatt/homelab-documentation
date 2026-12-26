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
| Encrypted internal web traffic | HTTPS for internal applications | Not deployed (not part of the current design) |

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

- Web traffic between devices on the home network and the reverse proxy is not encrypted, because HTTPS is not currently part of the deployed design. Access control relies on the private network and on each application's own login.
- Helpdesk database backups are held locally, on the same host, until copies on separate storage are in place.
- A successful backup job has not yet been proven by a full restore test.

</div>

## Public repository review

Before every public push:

1. Review changed files.
2. Search for likely secret patterns.
3. Check screenshots for private details.
4. Check diagrams for internal addresses and hostnames.
5. Confirm that examples are illustrative.
6. Remember that deleting a secret in a later commit does not remove it from Git history.

**Related:** [Remote access](../architecture/remote-access.md) &middot; [Network design](../architecture/network-design.md) &middot; [Backups and recovery](backups.md)
{ .related }
