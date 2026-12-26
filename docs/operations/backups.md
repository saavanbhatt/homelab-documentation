# Backups and recovery

## Current backup coverage

Homelab Helpdesk has an automated database backup process. Compressed database dumps are retained locally with a limited rolling retention period.

This protects ticket data against some application-level failures, but a local backup on the same host is not a complete disaster-recovery strategy.

## Recovery principles

1. Identify the data and service that need recovery.
2. Confirm that a suitable backup exists.
3. Check backup integrity before attempting restoration.
4. Restore into a controlled environment where practical.
5. Verify application functionality and data consistency.
6. Record the outcome and update the recovery procedure.

## Planned improvements

- Test a full Helpdesk database restoration.
- Review backup coverage for important VMs and containers.
- Keep copies of critical backups on separate storage.
- Document recovery priorities and dependencies.
- Periodically test that backups are usable.

Never commit backup files, database exports or credentials to this public repository.
