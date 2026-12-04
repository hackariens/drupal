# AGENTS.md

Drupal site template: Docker Swarm stack (koromerzhin/php Apache + lampy infra) orchestrated by Taskfile; `taskfiles/` is a git submodule (koromerzhin/taskfiles).

## Prerequisites

- `task`, Docker, Node (`.nvmrc` = 24). Clone with `git clone --recursive`.

## Setup

```sh
cp .env.example .env   # edit values; .env is gitignored
task env:validate
task create:apps       # docker run composer create-project drupal/recommended-project apps
```

- `task exec` bootstraps everything: copysql, getapacheconf, getpull-image, deploys, waits. Requires `./lampy` (clone `koromerzhin/lampy` 6.1.1 there); FOLDERLAMPY defaults to `./lampy`.

## Commands

- `task --list` / `task help` — available tasks.
- `task shell` — shell in the `www` container; `task cmd COMMAND="..."` runs a command; `task composer:exec CMD="..."`.
- `task lint:yml`, `task lint:md CONFIG=./taskfiles/.markdownlint.json`, `task lint:shell`, `task lint:action`, `task lint:docker`.
- `task validate` = lint:all + env:validate. `task test` = bats suite in `taskfiles/test/` (needs `bats`).
- E2E: `npx cypress run` (Cypress 16; spec in `cypress/e2e/spec.cy.js`; loads `.env`). CI runs with `continue-on-error`.

## Architecture

- `apps/` — generated Drupal site (gitignored; not versioned here).
- `conf/` — `php.ini-development`, generated `apache2/` (from `getapacheconf`).
- `database_init/` — seed SQL copied to lampy's mariadb init.
- `cypress/` — end-to-end tests; host is `drupal.traefik.me`.
- `.env` drives everything (STACK, SERVERNAME, DOCKERCOMPOSEFILE, FOLDERLAMPY, …).

## Conventions / gotchas

- Task names are unprefixed (`exec`, `copysql`, …); CI uses unprefixed.
- `apps/` is generated — don't hand-edit expecting it to persist; regenerate via `create:apps`.
- Submodule `taskfiles/` is pinned; update via git submodule, not by editing.
- External Docker networks `proxylampy`, `serverlampy` must exist (lampy stack).
- Branches: work on `develop`, PRs to `develop`; releases from `main` via `npm run release` (release-it).
- `.env` must define `PROJECT_NAME` and `ENVIRONMENT` for `env:validate`.
