# 10 Docker commands most people never use: the full list

From The Deploy Lab reel "10 Docker commands most people never use". Free. Every command checked with `docker <command> --help` on Docker CLI 29.10.

| # | Command | What it does | Try it |
|---|---|---|---|
| 1 | `docker system df` | Disk used by images, containers, volumes and build cache, and how much you can reclaim | `docker system df -v` for a per-item breakdown |
| 2 | `docker system prune` | Removes stopped containers, unused networks, dangling images and unused build cache (asks first) | Add `-a` to also remove unused images. Read the prompt before you say yes |
| 3 | `docker stats` | Live CPU, memory, network and disk I/O per running container | `docker stats --no-stream` for one snapshot |
| 4 | `docker top` | The processes running inside a container, without opening a shell | `docker top <container>` |
| 5 | `docker diff` | Files a container added (A), changed (C) or deleted (D) since it started | `docker diff <container>` |
| 6 | `docker cp` | Copies files between a container and your machine, both ways | `docker cp <container>:/app/log.txt .` |
| 7 | `docker history` | Every layer of an image, the step that made it and its size | `docker history --no-trunc <image>`: find the fat layer |
| 8 | `docker events` | A live feed of what the Docker engine does (start, die, pull, ...) | `docker events --filter type=container` |
| 9 | `docker init` | Asks a few questions, then writes a Dockerfile, compose.yaml and .dockerignore for your project | Run it in an empty copy of your project first |
| 10 | `docker compose watch` | Syncs or rebuilds your services when you save a file | Needs a `develop: watch:` section in compose.yaml |

## Learn more (official docs only)

- Docker CLI reference: https://docs.docker.com/reference/cli/docker/
- docker init: https://docs.docker.com/reference/cli/docker/init/
- Compose watch: https://docs.docker.com/compose/how-tos/file-watch/

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
