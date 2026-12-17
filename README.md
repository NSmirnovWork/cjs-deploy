# CJS deploy

Taskfiles that sync the CJS workspace repositories and run the docker dev stack.

## Requirements

* Git
* yq - https://github.com/mikefarah/yq
* Task - https://taskfile.dev/docs/installation

## Setup

Clone this repository as `deploy/` in the workspace folder and run the commands from it.

```sh
cp config/.env.example config/.env   # set GIT_HOST when you use an SSH host alias
task setup:setup                     # clone or update all repos of config/workspace.yaml
task git:clone NAME=app              # one repo
```

The repos are cloned next to `deploy/`: `app`, `app-fe`, `docker`, `app-proxy`, `demo`, `toolf-lib`, `toolf-fe-lib`.
`ENV=stage task setup:setup` selects the branches of another environment (default `dev`).

The sync never discards local work: it pulls fast-forward only and does not switch the branch of a repo that has
uncommitted changes.

## Docker

```sh
task docker:up                          # also: docker:rebuild, docker:down
task docker:log SERVICE=app
task docker:migration -- upgrade head
task docker:typecheck
task docker:test                        # -- <path> for other tests
task docker:cache:clear
```

The docker tasks need `docker/docker-compose.yaml` and `docker/.env.local`. Create it once from the example:

```sh
cp ../docker/.env.local.example ../docker/.env.local
```

The app is then at http://localhost:8090 (API at `/api/`). `docker/.env` (written by `setup:setup`) names the compose
project; the tasks pass both env files to compose.
