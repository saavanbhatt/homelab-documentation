# Homelab Documentation

[![Documentation](https://img.shields.io/badge/Documentation-Live-brightgreen?style=for-the-badge)](https://saavanbhatt.github.io/homelab-documentation/)
[![MkDocs](https://img.shields.io/badge/MkDocs-Material-blue?style=for-the-badge&logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)
[![Status](https://img.shields.io/badge/Project-Active-success?style=for-the-badge)](#)

A central documentation repository for my personal homelab, covering its infrastructure, networking, services, architecture and operational procedures.

**[Visit the Documentation Website →](https://saavanbhatt.github.io/homelab-documentation/)**

---

## Overview

This project documents the design, deployment and ongoing development of my personal homelab.

The environment is built around Proxmox VE and a collection of self-hosted services, with a focus on infrastructure management, network services, monitoring, automation, security and remote access.

The documentation records the architecture, configuration decisions, deployment processes and lessons learned throughout the project.

## Infrastructure & Services

The homelab currently includes:

| Area | Technologies |
|---|---|
| Virtualisation | Proxmox VE |
| Operating Systems | Debian, Ubuntu Server, Ubuntu Desktop |
| DNS & Network Services | Pi-hole, Nebula Sync |
| Reverse Proxy | Nginx Proxy Manager |
| Monitoring & Alerts | Uptime Kuma, Pushover |
| Helpdesk | Custom Homelab Helpdesk |
| Automation | Docker Compose, webhook integrations |
| Media Server | Jellyfin |
| Dashboards | Homarr, Homelab Operations Centre |
| Remote Access | Tailscale |
| Documentation | MkDocs, Material for MkDocs, GitHub Pages |

## Operations Centre

The Homelab Operations Centre is a live infrastructure dashboard on the native GNOME lock screen of the management workstation. Its first stable operational release, v1.1.0, was completed on 31 December 2026.

See the [project showcase](docs/operations/operations-centre.md) for its architecture, acceptance results and limitations.

## Documentation

The documentation website contains the detailed project information, organised into the following areas:

- **Architecture** – infrastructure design and network architecture.
- **Infrastructure** – Proxmox hosts, virtual machines and containers.
- **Services** – documentation for deployed applications and services.
- **Operations** – the Operations Centre, maintenance, backups, monitoring and recovery procedures.
- **Development** – project implementation and configuration details.
- **Roadmap** – planned improvements and future development.

Visit the [documentation website](https://saavanbhatt.github.io/homelab-documentation/) for the full content.

## Repository Structure

```text
homelab-documentation/
├── docs/                  # Documentation pages
│   ├── architecture/
│   ├── infrastructure/
│   ├── services/
│   ├── operations/
│   ├── development/
│   └── roadmap/
├── .github/
│   └── workflows/         # Documentation deployment workflow
├── mkdocs.yml             # MkDocs configuration
└── README.md              # Repository overview
```

*The directory structure may evolve as the documentation grows.*

## Built With

- [MkDocs](https://www.mkdocs.org/) – documentation generator.
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) – documentation theme.
- [GitHub Pages](https://pages.github.com/) – website hosting.
- [GitHub Actions](https://github.com/features/actions) – automated documentation builds and publishing.

## Deployment

The documentation website is automatically built and published through GitHub Actions.

The deployment workflow:

1. Installs the documentation dependencies.
2. Builds the MkDocs website.
3. Publishes the generated site to the `gh-pages` branch.
4. GitHub Pages serves the published documentation.

Documentation source files are maintained in the main repository branch.

## Security & Privacy

This repository is intended for public viewing.

Sensitive information is deliberately excluded, including:

- Passwords and credentials.
- API keys, tokens and authentication secrets.
- Private network configuration and sensitive internal details.
- Personal information and private operational data.

Configuration examples are sanitised before publication.

## Project Status

This is an ongoing personal infrastructure project. The documentation is updated as services are introduced, configurations change and improvements are made.

---

**Maintained as part of my personal IT infrastructure and learning portfolio.**
