# Homelab Documentation

Public documentation for a personal homelab covering virtualisation, networking, DNS, self-hosted services, monitoring, remote access and day-to-day operations.

**Live site:** <https://saavanbhatt.github.io/homelab-documentation/>

The website is built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), and is published to GitHub Pages by GitHub Actions.

## Repository layout

| Path | Contents |
|---|---|
| `docs/` | Markdown pages, grouped by section (architecture, services, infrastructure, operations, development, roadmap) |
| `docs/stylesheets/extra.css` | The site's visual identity: palette, typography, status badges, cards, diagram styling |
| `docs/assets/` | Favicon |
| `mkdocs.yml` | Site configuration, theme, Markdown extensions and navigation |
| `.github/workflows/deploy.yml` | Builds the site and publishes it to the `gh-pages` branch |

## Local preview

Requirements: Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

Open the local address printed by MkDocs (normally `http://127.0.0.1:8000`). Diagrams are drawn in the browser by Mermaid, so the page needs internet access to load it.

## Build the website

```bash
mkdocs build --strict
```

The generated website is written to `site/`. `--strict` turns broken links, missing pages and broken anchors into errors, which is how the deployment workflow runs it too.

## Writing documentation

### Status badges

Use these in tables and page headers so every claim is clearly labelled:

```html
<span class="status">Operational</span>
<span class="status status--dev">In development</span>
<span class="status status--planned">Planned</span>
<span class="status status--verify">Not verified</span>
```

Only mark something *Operational* once it is deployed and tested. Mark anything uncertain *Not verified*, or use a verification callout:

```markdown
!!! verify "Not yet verified: short title"
    What needs confirming, and why it matters.
```

### Diagrams

Write [Mermaid](https://mermaid.js.org/) diagrams in a `mermaid` code fence. Wrap them in `<div class="diagram" markdown>` so wide diagrams scroll on small screens instead of shrinking. Diagrams must only show infrastructure that is actually documented, and must never contain private addresses or hostnames.

### Service pages

Start each service page with the `svc-meta` block (status, category, what it runs on, project link). Copy an existing service page as a template.

## Publishing

The GitHub Actions workflow in `.github/workflows/deploy.yml` runs when changes are pushed to the `main` branch. It builds the site with `mkdocs build --strict` and publishes the result to the **`gh-pages`** branch.

In the repository settings, open **Pages** and set the source to **Deploy from a branch**, with branch **`gh-pages`** and folder **`/ (root)`**.

> **Note:** The workflow pushes to a branch, so the Pages source must be that branch. Setting the source to "GitHub Actions" does not publish the `gh-pages` branch.

## Public-information policy

This repository is public. It intentionally avoids publishing private network addresses, private hostnames, credentials, API tokens, encryption keys, `.env` files, personal account details or sensitive configuration exports.

Review all changes before publishing. Examples in the documentation are illustrative and should not be treated as a copy of private configuration.

## Documentation status

Pages describe the known implementation at a high level. Details that have not yet been verified are identified as such, and planned work is not described as completed.
