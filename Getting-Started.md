# Getting started

Today the repository contains documentation, the project's agent skills and the tooling definition. The apps are not created yet, so there is nothing to run beyond the setup below. This page grows as each app lands.

## Requirements

- Git
- [mise](https://mise.jdx.dev/). Tower never asks you to install tools globally; every tool is pinned in `mise.toml`.
- A GitHub account with SSH access, if you plan to contribute.

## Set up the repository

```sh
git clone git@github.com:byzandome/tower.git
cd tower
mise install
mise run setup
```

`mise install` installs the pinned tools from `mise.toml`: Node, Python, Java, Clojure, the GitHub CLI and `agent-browser`.

`mise run setup` installs everything the project's agent skills depend on:

| Task | What it does |
|---|---|
| `setup:agent-browser` | Downloads the Chrome build used by `agent-browser` |
| `setup:ub-tools` | Clones the quality-gate tools into `.tools/` (ignored by git) |
| `setup:gh-secure` | Installs or upgrades the `gh-secure` extension for the GitHub CLI |

## Read before you change anything

1. [GLOSSARY.md](https://github.com/byzandome/tower/blob/main/GLOSSARY.md), so you use the same words as the code.
2. The [architecture decisions](https://github.com/byzandome/tower/tree/main/docs/adr).
3. [Working on Tower](Working-on-Tower) for branches, commits and pull requests.

## Planned: running the platform locally

Not available yet. The design is:

- Docker Compose for development only, with PostgreSQL, a test mail inbox (Mailpit) and S3-compatible storage (MinIO), started through mise tasks.
- The API, the web app and the admin app run with pnpm and Turborepo.
- The iOS app opens in Xcode and the Android app in Android Studio or through Gradle.

Production deployment is intentionally undecided. See [How Tower is built](How-Tower-Is-Built).
