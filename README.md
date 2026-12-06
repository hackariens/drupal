# @hackariens/drupal

![Version](https://img.shields.io/github/v/tag/hackariens/drupal)

Template de site internet sous Drupal, déployé en stack Docker Swarm via Taskfile.

## Prérequis

- [task](https://taskfile.dev/)
- [nodejs](https://nodejs.org/) (voir `.nvmrc`)
- Docker (Swarm activé)
- `git clone --recursive`

## Installation

```sh
git clone --recursive git@github.com:hackariens/drupal.git drupal
cd drupal
cp .env.example .env   # puis ajuster les valeurs
task env:validate
task create:apps       # composer create-project drupal/recommended-project apps
```

Cloner l'infrastructure lampy dans `./lampy` (branche/tag `6.1.1`) :

```sh
git clone --branch 6.1.1 git@github.com:koromerzhin/lampy.git lampy
```

## Lancement

```sh
task exec
```

Enchaîne : copie du SQL, récupération de la conf Apache, pull des images, déploiement de la stack, attente de disponibilité. Le site est accessible sur `https://drupal.traefik.me`.

## Commandes utiles

```sh
task --list                 # liste des tâches
task shell                  # shell dans le conteneur www
task cmd COMMAND="..."      # commande dans le conteneur
task composer:exec CMD="..." # commande Composer
task ls                     # état des services de la stack
task remove                 # suppression de la stack
```

## Lint / validation

```sh
task lint:yml
task lint:md CONFIG=./taskfiles/.markdownlint.json
task lint:shell
task lint:action
task lint:docker
task validate               # lint:all + env:validate
```

## Git hooks

```sh
npm run hooks:install       # active .githooks (pre-commit, commit-msg, pre-push)
```

## Tests

- E2E Cypress : `npx cypress run` (spec `cypress/e2e/spec.cy.js`, charge `.env`).
- Bats (taskfiles) : `task test` (nécessite `bats`).

## Structure

- `apps/` — code Drupal généré (gitignored, non versionné ici).
- `conf/` — `php.ini-development`, conf Apache générée (`getapacheconf`).
- `database_init/` — SQL d'amorçage copié vers lampy.
- `cypress/` — tests end-to-end.
- `taskfiles/` — submodule `koromerzhin/taskfiles` (épinglé).
- `.env` — configuration (gitignored).

## Contribution

Travailler sur `develop`, PR vers `develop`. Release depuis `main` via `npm run release` (release-it). Voir `taskfiles/CONTRIBUTING.md`.

## Auteur

**Koromerzhin** — <https://www.letoullec.fr>
