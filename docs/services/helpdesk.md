# Homelab Helpdesk

**Category:** Support and automation  
**Status:** Operational

## Purpose

Homelab Helpdesk is a custom support-ticket application created for household IT support. It provides a simple way to submit and manage support requests.

The household-facing workflow is designed to be straightforward, while administrative functions are kept separate.

## Deployment

The application runs on the Docker application server and uses PostgreSQL for persistent ticket data.

Database backups are generated on a schedule and retained locally. Backup restoration should be tested periodically.

## Monitoring integration

Uptime Kuma is integrated with the helpdesk so service outages can create and update support tickets. The intended lifecycle is:

1. A monitored service becomes unavailable.
2. A ticket is created for the outage.
3. Further events update the existing ticket rather than creating unnecessary duplicates.
4. When the service recovers, the ticket is resolved.

The integration has been tested, including outage and recovery behaviour.

## Email notifications

Administrator email notifications are configured for relevant ticket lifecycle events, including ticket creation, updates and resolution.

## Operational considerations

- Protect database credentials and application secrets.
- Keep database backups outside version control.
- Test restoration procedures.
- Review ticket automation after application or monitoring upgrades.
- Never publish real ticket data or personal information.

This page intentionally does not document private endpoints, credentials, mail-server details or webhook secrets.
