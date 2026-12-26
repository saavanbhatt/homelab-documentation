# Homelab Documentation

Public documentation for a personal homelab covering virtualisation, networking, DNS, self-hosted services, monitoring, remote access and day-to-day operations.

The website is built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), and is intended to be published using GitHub Pages.

## Local preview

Requirements: Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
mkdocs serve
```

Open the local address printed by MkDocs (normally `http://127.0.0.1:8000`).

## Build the website

```bash
mkdocs build --strict
```

The generated website is written to `site/`.

## Publishing

The GitHub Actions workflow in `.github/workflows/deploy.yml` builds the site and deploys it to GitHub Pages when changes are pushed to the `main` branch.

In the repository settings, open **Pages** and set the build and deployment source to **GitHub Actions**.

## Public-information policy

This repository is public. It intentionally avoids publishing private network addresses, private hostnames, credentials, API tokens, encryption keys, `.env` files, personal account details or sensitive configuration exports.

Review all changes before publishing. Examples in the documentation are illustrative and should not be treated as a copy of private configuration.

## Documentation status

This is the initial documentation baseline. Pages describe the known implementation at a high level. Details that have not yet been verified are identified as such, and planned work is not described as completed.
