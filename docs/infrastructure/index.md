---
description: The operating systems, container platform and storage approach that host the homelab services.
---

# Infrastructure

This section documents the operating systems, container platform and storage approach used by the homelab.

The goal is to explain how services are hosted and maintained without publishing private machine identifiers or configuration secrets.

<div class="grid cards compact" markdown>

-   :material-cube-outline: **Docker environment**

    Docker Compose on a dedicated Ubuntu Server VM, hosting most application services.

    <span class="status">Operational</span>

    [:octicons-arrow-right-24: Docker environment](docker.md)

-   :material-server: **Linux systems**

    Debian and Ubuntu Server across the containers and virtual machines, with Ubuntu Desktop on the management workstation.

    <span class="status">Operational</span>

    [:octicons-arrow-right-24: Linux systems](linux.md)

-   :material-harddisk: **Storage**

    Local SSD-backed storage today, with a media enclosure planned.

    <span class="status">Operational</span> <span class="status status--planned">Expansion planned</span>

    [:octicons-arrow-right-24: Storage](storage.md)

</div>

For how these pieces fit together physically and logically, see the [architecture overview](../architecture/overview.md) and [virtualisation](../architecture/virtualisation.md).
