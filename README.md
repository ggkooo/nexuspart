<div align="center">

# NexusPart

**Workspace that groups every NexusPart repository**

![Repositories](https://img.shields.io/badge/repositories-3-blue)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)

</div>

---

## Overview

NexusPart is an electronic components inventory platform. Teams register their parts (ESP32 boards, sensors, jumpers, tools), track stock per location, log what gets used in each assembled circuit and get low-stock alerts based on a minimum quantity configured per component. A components marketplace that compares prices and ratings across online stores is planned on top of it.

This repository doesn't hold any code of its own: it pins each project as a Git submodule, so the whole platform can be cloned, browsed and kept in sync from a single place.

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [`b-nexuspart`](https://github.com/ggkooo/b-nexuspart) | Inventory API: multi-tenant companies, categories, items with dynamic attributes, stock per location, circuits, low-stock alerts, auth and a round-robin gateway | Laravel 13, PHP 8.3 |
| [`f-nexuspart`](https://github.com/ggkooo/f-nexuspart) | Inventory dashboard: searchable stock table, product modals, stock issues, restock and recent changes | React 19, TypeScript, Vite, Tailwind CSS |
| [`s-nexuspart`](https://github.com/ggkooo/s-nexuspart) | Price and catalog collector: polite store crawling, price history and exact model identification, starting with ESP32 on Mercado Livre | Node.js 24, TypeScript, SQLite |

The prefix tells the role of each repository: `b-` backend, `f-` frontend, `s-` scraper.

## Project structure

```
nexuspart/
├── b-nexuspart/   # Inventory API
├── f-nexuspart/   # Inventory dashboard
└── s-nexuspart/   # Price and catalog collector
```

## Getting started

Requires Git with SSH access to the repositories above.

```bash
git clone --recurse-submodules git@github.com:ggkooo/nexuspart.git
cd nexuspart
```

Already cloned without the submodules:

```bash
git submodule update --init
```

Each repository has its own README with its setup, environment variables and scripts.

## Updating the pinned versions

Each submodule is pinned to a specific commit. To move them all to the latest commit of their branch and record it here:

```bash
git submodule update --remote
git add b-nexuspart f-nexuspart s-nexuspart
git commit -m "chore: update the repositories"
```

## License

Private and proprietary.
