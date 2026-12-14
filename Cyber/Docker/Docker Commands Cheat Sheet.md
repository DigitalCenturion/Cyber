# Docker Commands Cheat Sheet

Nov 18, 2026 · @Beka

Every command you need day to day, grouped by task. Placeholders: `<container>` = name or ID, `<image>` = `name:tag`, `<volume>` / `<network>` = name.

## Setup & system info

| Command | What it does |
| --- | --- |
| `docker version` | Client and server (engine) versions |
| `docker info` | System-wide info: storage driver, container/image counts, resources |
| `docker --help` / `docker <cmd> --help` | Help for any command |
| `docker context ls` | List contexts (local engine, remote hosts) |
| `docker context use <name>` | Switch which engine the CLI talks to |
| `docker system events` | Live stream of engine events |
| `docker init` | Generate Dockerfile, compose.yaml and .dockerignore for a project |

## Images

| Command | What it does |
| --- | --- |
| `docker pull <image>` | Download an image (defaults to `:latest`) |
| `docker pull --platform linux/arm64 <image>` | Pull a specific architecture |
| `docker images` / `docker image ls` | List local images |
| `docker images -a` | Include intermediate layers |
| `docker image ls --filter dangling=true` | Untagged (dangling) images |
| `docker search <term>` | Search Docker Hub |
| `docker tag <image> <new-name:tag>` | Add another name/tag to an image |
| `docker rmi <image>` | Remove an image (`-f` to force) |
| `docker image history <image>` | Layers and the instruction that made each |
| `docker image inspect <image>` | Full JSON metadata (env, entrypoint, layers) |
| `docker save -o app.tar <image>` | Export image(s) to a tar archive |
| `docker load -i app.tar` | Import images from a tar archive |
| `docker commit <container> <image>` | Snapshot a container into a new image |
| `docker scout quickview <image>` | Vulnerability summary (Docker Scout) |
| `docker scout cves <image>` | List CVEs in an image |

## Containers

### Running: `docker run` flags

```bash
docker run -d --name web -p 8080:80 -e APP_ENV=prod -v data:/var/lib/app --restart unless-stopped nginx:alpine
```

| Flag | Meaning |
| --- | --- |
| `-d` | Detached (run in background) |
| `-it` | Interactive with a terminal (e.g. `docker run -it ubuntu bash`) |
| `--rm` | Remove the container when it exits |
| `--name <name>` | Give the container a name |
| `-p 8080:80` | Publish host port 8080 to container port 80 |
| `-P` | Publish all EXPOSEd ports to random host ports |
| `-e KEY=value` / `--env-file .env` | Set environment variables |
| `-v <volume>:/path` | Mount a named volume |
| `-v $(pwd):/app` | Bind-mount a host directory |
| `--mount type=bind,src=...,dst=...,readonly` | Explicit mount syntax |
| `-w /app` | Working directory inside the container |
| `--network <network>` | Attach to a network |
| `--restart no/on-failure/always/unless-stopped` | Restart policy |
| `--memory 512m` / `--cpus 1.5` | Resource limits |
| `-u 1000:1000` | Run as a given user:group |
| `--entrypoint sh` | Override the image entrypoint |
| `--platform linux/amd64` | Run a specific architecture |
| `--gpus all` | Expose GPUs (NVIDIA toolkit required) |
| `--read-only` | Read-only root filesystem |
| `--init` | Run a tiny init as PID 1 (signal handling, zombie reaping) |

### Lifecycle

| Command | What it does |
| --- | --- |
| `docker ps` | Running containers |
| `docker ps -a` | All containers, including stopped |
| `docker ps -q` | IDs only (useful in scripts) |
| `docker create <image>` | Create without starting |
| `docker start <container>` | Start a stopped container (`-a` to attach) |
| `docker stop <container>` | Graceful stop (SIGTERM, then SIGKILL after 10 s; `-t` to change) |
| `docker restart <container>` | Stop then start |
| `docker kill <container>` | Immediate SIGKILL (`-s` for another signal) |
| `docker pause` / `docker unpause <container>` | Freeze / resume all processes |
| `docker rm <container>` | Remove a stopped container (`-f` to force-remove running) |
| `docker rename <old> <new>` | Rename a container |
| `docker update --restart always <container>` | Change restart policy or limits on the fly |
| `docker wait <container>` | Block until it exits; prints exit code |
| `docker attach <container>` | Attach to its main process (detach: Ctrl-P Ctrl-Q) |

## Inspect & debug

| Command | What it does |
| --- | --- |
| `docker logs <container>` | Show container output |
| `docker logs -f --tail 100 <container>` | Follow the last 100 lines |
| `docker logs --since 10m -t <container>` | Last 10 minutes, with timestamps |
| `docker exec -it <container> sh` | Open a shell inside a running container (`bash` if available) |
| `docker exec -u root <container> <cmd>` | Run a command as root |
| `docker inspect <container>` | Full JSON: config, mounts, network, state |
| `docker inspect -f '{{.State.Status}}' <container>` | Pull one field with a Go template |
| `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>` | Container IP address |
| `docker stats` | Live CPU, memory, network, I/O for all containers (`--no-stream` for one snapshot) |
| `docker top <container>` | Processes running inside |
| `docker port <container>` | Port mappings |
| `docker diff <container>` | Files added (A), changed (C), deleted (D) vs the image |
| `docker cp <container>:/path/file ./` | Copy from container to host |
| `docker cp ./file <container>:/path/` | Copy from host to container |
| `docker export <container> -o fs.tar` | Export the container filesystem as a tar |
| `docker debug <container>` | Debug shell with tools, even in slim/distroless images (Docker Desktop / Pro) |

## Building images

| Command | What it does |
| --- | --- |
| `docker build -t myapp:1.0 .` | Build from the Dockerfile in the current directory |
| `docker build -f docker/Dockerfile.prod -t myapp .` | Use a different Dockerfile |
| `docker build --build-arg VERSION=2.1 -t myapp .` | Pass a build argument (`ARG VERSION`) |
| `docker build --target builder -t myapp:dev .` | Stop at a named multi-stage target |
| `docker build --no-cache -t myapp .` | Ignore the layer cache |
| `docker build --pull -t myapp .` | Always pull a newer base image |
| `docker build --progress=plain .` | Full, uncollapsed build output |
| `docker build --secret id=npm,src=$HOME/.npmrc .` | Mount a secret at build time (`RUN --mount=type=secret,id=npm`) |
| `docker buildx ls` | List builders |
| `docker buildx create --use --name multi` | Create and select a new builder |
| `docker buildx build --platform linux/amd64,linux/arm64 -t user/app:1.0 --push .` | Multi-architecture build and push |
| `docker buildx build --cache-to type=registry,ref=user/app:cache --cache-from type=registry,ref=user/app:cache .` | Share build cache through a registry |
| `docker buildx du` / `docker builder prune` | Show / clear build cache |

Keep a `.dockerignore` next to the Dockerfile (e.g. `.git`, `node_modules`, `*.log`, `.env`) so builds stay small and secrets stay out of the context.

## Dockerfile reference

| Instruction | Purpose |
| --- | --- |
| `FROM node:22-alpine AS build` | Base image; `AS` names a stage for multi-stage builds |
| `WORKDIR /app` | Set working directory (created if missing) |
| `COPY package*.json ./` | Copy files from the build context |
| `COPY --from=build /app/dist ./dist` | Copy from an earlier stage |
| `ADD <url or archive> /dest` | Like COPY, but fetches URLs and auto-extracts local tars; prefer COPY |
| `RUN npm ci` | Run a command at build time (each RUN = a layer) |
| `RUN --mount=type=cache,target=/root/.npm npm ci` | Persistent build cache for package managers |
| `ENV NODE_ENV=production` | Environment variable for build and runtime |
| `ARG VERSION=1.0` | Build-time variable (`--build-arg`) |
| `EXPOSE 3000` | Document the listening port (does not publish it) |
| `USER node` | Run subsequent steps and the container as this user |
| `VOLUME /data` | Declare a mount point |
| `CMD ["node", "server.js"]` | Default command; overridden by `docker run` args |
| `ENTRYPOINT ["docker-entrypoint.sh"]` | Fixed executable; CMD becomes its default args |
| `HEALTHCHECK --interval=30s CMD curl -f http://localhost:3000/health` | Container health probe; a non-zero exit marks it unhealthy |
| `LABEL org.opencontainers.image.source=...` | Metadata |
| `SHELL ["/bin/bash", "-c"]` | Change the shell used by RUN |
| `STOPSIGNAL SIGINT` | Signal sent by `docker stop` |

### Example: multi-stage Node app

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
HEALTHCHECK CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

Order instructions from least to most frequently changed (dependencies before source code) to get the most out of the layer cache. Use the exec form (`["cmd", "arg"]`) for CMD and ENTRYPOINT so signals reach your process.

## Volumes & bind mounts

| Command | What it does |
| --- | --- |
| `docker volume create <volume>` | Create a named volume |
| `docker volume ls` | List volumes |
| `docker volume inspect <volume>` | Details, including the host mountpoint |
| `docker volume rm <volume>` | Remove a volume |
| `docker volume prune` | Remove unused anonymous volumes (`-a` for all unused) |
| `docker run -v <volume>:/data <image>` | Mount a named volume (Docker-managed, survives `rm`) |
| `docker run -v $(pwd):/app <image>` | Bind mount a host directory (live edits) |
| `docker run -v $(pwd)/conf:/etc/app:ro <image>` | Read-only mount |
| `docker run --tmpfs /tmp <image>` | In-memory filesystem |
| `docker run --volumes-from <container> <image>` | Reuse another container's volumes |

Back up a volume to a tar file:

```bash
docker run --rm -v <volume>:/data -v $(pwd):/backup alpine tar czf /backup/vol.tgz -C /data .
```

Restore it:

```bash
docker run --rm -v <volume>:/data -v $(pwd):/backup alpine tar xzf /backup/vol.tgz -C /data
```

## Networking

| Command | What it does |
| --- | --- |
| `docker network ls` | List networks |
| `docker network create <network>` | Create a user-defined bridge network |
| `docker network create --driver overlay <network>` | Multi-host network (Swarm) |
| `docker network create --subnet 172.28.0.0/16 <network>` | Custom subnet |
| `docker network inspect <network>` | Config and attached containers |
| `docker network connect <network> <container>` | Attach a running container |
| `docker network disconnect <network> <container>` | Detach it |
| `docker network rm <network>` | Remove a network |
| `docker network prune` | Remove unused networks |
| `docker run --network host <image>` | Share the host's network stack (Linux) |
| `docker run --network none <image>` | No networking |
| `docker run -p 127.0.0.1:5432:5432 <image>` | Publish on localhost only |
| `docker run --add-host host.docker.internal:host-gateway <image>` | Let the container reach services on the host (Linux) |

| Driver | Use it for |
| --- | --- |
| `bridge` | Default; containers on one host |
| `host` | No isolation, best network performance |
| `overlay` | Containers across Swarm nodes |
| `macvlan` | Container gets its own MAC/IP on the LAN |
| `none` | Fully isolated |

On a user-defined network, containers reach each other by container name (built-in DNS). The default `bridge` network does not offer this.

## Docker Compose

Compose v2 is `docker compose` (space, built into the CLI); the old `docker-compose` binary is retired. It reads `compose.yaml` (or `docker-compose.yml`) in the current directory.

| Command | What it does |
| --- | --- |
| `docker compose up` | Create and start all services (foreground) |
| `docker compose up -d` | Start in the background |
| `docker compose up -d --build` | Rebuild images before starting |
| `docker compose up -d <service>` | Start one service (and its dependencies) |
| `docker compose down` | Stop and remove containers and networks |
| `docker compose down -v` | Also remove named volumes (deletes data) |
| `docker compose ps` | Status of the project's containers |
| `docker compose logs -f <service>` | Follow logs |
| `docker compose exec <service> sh` | Shell into a running service |
| `docker compose run --rm <service> <cmd>` | One-off command in a new container |
| `docker compose build` | Build or rebuild service images |
| `docker compose pull` | Pull the latest service images |
| `docker compose restart <service>` | Restart a service |
| `docker compose stop` / `docker compose start` | Stop / start without removing |
| `docker compose up -d --scale web=3` | Run 3 replicas of a service |
| `docker compose config` | Show the fully resolved config (validates the file) |
| `docker compose watch` | Sync or rebuild on file changes (uses `develop.watch`) |
| `docker compose -f compose.yaml -f compose.prod.yaml up -d` | Layer override files |
| `docker compose -p myproj up -d` | Set the project name |
| `docker compose --profile debug up` | Include services in a profile |
| `docker compose ls` | List running Compose projects |

### Example compose.yaml

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 5

volumes:
  db-data:
```

Services reach each other by service name (here, `web` connects to `db:5432`). The top-level `version:` key is obsolete and can be dropped.

## Registries

| Command | What it does |
| --- | --- |
| `docker login` | Log in to Docker Hub |
| `docker login ghcr.io -u <user>` | Log in to another registry (GitHub, ECR, GCR, ACR...) |
| `echo $TOKEN \| docker login ghcr.io -u <user> --password-stdin` | Non-interactive login for CI |
| `docker logout [registry]` | Log out |
| `docker tag myapp:1.0 user/myapp:1.0` | Tag for Docker Hub (`user/repo:tag`) |
| `docker tag myapp:1.0 ghcr.io/org/myapp:1.0` | Tag for another registry (`registry/path:tag`) |
| `docker push user/myapp:1.0` | Upload the image |
| `docker push --all-tags user/myapp` | Push every local tag of a repo |
| `docker manifest inspect <image>` | See the platforms in a multi-arch image |
| `docker run -d -p 5000:5000 --name registry registry:2` | Run a local private registry |

## Cleanup & disk usage

| Command | What it removes |
| --- | --- |
| `docker system df` | Nothing; shows space used by images, containers, volumes, build cache (`-v` for detail) |
| `docker container prune` | All stopped containers |
| `docker image prune` | Dangling (untagged) images |
| `docker image prune -a` | All images not used by any container |
| `docker volume prune` | Unused anonymous volumes (`-a` includes named) |
| `docker network prune` | Unused networks |
| `docker builder prune` | Build cache (`-a` for all of it) |
| `docker system prune` | Stopped containers, unused networks, dangling images, build cache |
| `docker system prune -a --volumes` | Everything unused, including volumes (destructive) |
| `docker image prune -a --filter "until=168h"` | Unused images older than 7 days |
| `docker rm -f $(docker ps -aq)` | Every container, running or not |
| `docker rmi $(docker images -q)` | Every image (fails for images in use) |

Add `-f` to any prune command to skip the confirmation prompt.

## Handy one-liners & tips

```bash
# Stop every running container
docker stop $(docker ps -q)

# Throwaway shell in a fresh container
docker run --rm -it alpine sh

# Shell into the most recently created container
docker exec -it $(docker ps -lq) sh

# Custom, readable ps output
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Filter containers by status, name or image
docker ps -a --filter status=exited
docker ps --filter name=web --filter ancestor=nginx

# Image sizes, sorted (largest last)
docker images --format "{{.Size}}\t{{.Repository}}:{{.Tag}}" | sort -h

# Why did it exit? Exit code and OOM flag
docker inspect -f '{{.State.ExitCode}} OOM={{.State.OOMKilled}}' <container>

# Health status
docker inspect -f '{{.State.Health.Status}}' <container>

# Serve the current folder over HTTP on port 8000
docker run --rm -p 8000:80 -v $(pwd):/usr/share/nginx/html:ro nginx:alpine

# Quick database for development
docker run -d --name pg -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:17

# Dump logs to a file
docker logs <container> > app.log 2>&1
```

- **Ctrl-P, Ctrl-Q** detaches from an `-it` container without stopping it.
- Pin image tags (`postgres:17.2`, or a `@sha256:` digest) in production instead of `latest`.
- One process per container; use Compose to wire services together.
- Run as a non-root `USER` and prefer slim, alpine or distroless base images.
- Never bake secrets into images; use `--secret` at build time and env vars or secret stores at runtime.
- `docker stop` sends SIGTERM to PID 1; if your app ignores it, add `--init` or use exec-form CMD.
- Set `DOCKER_DEFAULT_PLATFORM=linux/amd64` on Apple Silicon when an image has no arm64 build.
