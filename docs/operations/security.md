# Security practices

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

## Public repository review

Before every public push:

1. Review changed files.
2. Search for likely secret patterns.
3. Check screenshots for private details.
4. Check diagrams for internal addresses and hostnames.
5. Confirm that examples are illustrative.
6. Remember that deleting a secret in a later commit does not remove it from Git history.
