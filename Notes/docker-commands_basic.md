# Docker Commands: Practical Beginner's Guide

This guide explains common Docker commands, the flags you will see most often, what their defaults mean, and when to use them. The examples use Linux/macOS shell syntax; Windows users may need to adjust host paths.

> **Safety note:** Commands such as `docker rm`, `docker volume rm`, and `docker volume prune` delete resources. Check the target with `docker ps -a`, `docker volume ls`, or `docker volume inspect` before removing anything.

## 1. A few Docker basics

- An **image** is a template used to create containers. Example: `nginx:alpine`.
- A **container** is a running or stopped instance of an image. Removing a container does not normally remove a named volume attached to it.
- A container's writable layer is temporary: changes there disappear when the container is removed. Use a volume or bind mount for data that must outlive a container.
- A **port mapping** makes a container port reachable through a host port. It does not configure the application inside the container to listen on that port.

In image names such as `nginx:alpine`, `alpine` is the tag. If you omit the tag, Docker uses `latest` by default. `latest` is a tag name, not a guarantee that the image is the newest or a stable production version. For repeatable work, choose an intentional version tag.

## 2. Quick command reference

| Goal | Command | Notes |
|---|---|---|
| Get command help | `docker --help` or `docker <command> --help` | The command-specific help shows its available options. |
| Download an image | `docker pull nginx:alpine` | Usually optional before `docker run`; Docker pulls a missing image automatically. |
| Build from a Dockerfile | `docker build -t my-app:dev .` | `.` is the build context (files Docker can use). |
| Run a container | `docker run --name web -d -p 8080:80 nginx:alpine` | Creates and starts a new container. |
| List running containers | `docker ps` | Stopped containers are not shown. |
| List all containers | `docker ps -a` | Includes stopped containers. |
| View logs | `docker logs web` | Add `-f` to follow new log output. |
| Run a command in a running container | `docker exec web <command>` | For example, `docker exec web ls /usr/share/nginx/html`. |
| Open an interactive shell | `docker exec -it web /bin/sh` | The container must already be running. |
| Stop gracefully | `docker stop web` | Sends `SIGTERM`, waits, then sends `SIGKILL` if needed. |
| Force-stop | `docker kill web` | Sends `SIGKILL` immediately by default. Use only when appropriate. |
| Remove a stopped container | `docker rm web` | Does not remove named volumes. |
| List volumes | `docker volume ls` | Shows Docker-managed volumes. |
| Inspect a volume | `docker volume inspect site-data` | Shows its driver and mount point. |

## 3. `docker run`: common flags and defaults

A general form is:

```sh
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

Each `docker run` creates a **new** container. Use `docker start` to start an existing stopped container instead.

| Flag | Example | If omitted / when to use |
|---|---|---|
| `-d`, `--detach` | `docker run -d nginx:alpine` | Without it, the process runs attached to your terminal and its output appears there. Use `-d` for a background service. |
| `--name` | `--name web` | Docker generates a name if omitted. A name is easier to reuse in commands than a changing container ID. Names must be unique among existing containers. |
| `-p`, `--publish` | `-p 8080:80` | Without it, the container port is not published on a host port. Format is `HOST_PORT:CONTAINER_PORT`; the app must listen on the container port. |
| `-e`, `--env` | `-e APP_MODE=dev` | Without it, the variable is not added by this option; the image may still define its own defaults. Use for application configuration, not for putting secrets in shared command history. |
| `-v`, `--volume` | `-v site-data:/data` | Without a mount, files written in the container stay in its writable layer and are lost when that container is removed. See the volume section below. |
| `--mount` | `--mount type=volume,source=site-data,target=/data` | More explicit mount syntax. Prefer it when you want the mount type and source/target to be easy to read. |
| `-i`, `--interactive` | `-i` | Keeps standard input open. Commonly paired with `-t` for a shell. |
| `-t`, `--tty` | `-t` | Allocates a terminal. Commonly paired with `-i`: `-it`. Without a TTY, programs may not provide interactive terminal behavior. |
| `--rm` | `--rm` | Leaves the stopped container available for inspection by default. Add `--rm` for disposable one-off containers that should be removed automatically when they exit; attached anonymous volumes are removed too, but named volumes remain. |
| `--restart` | `--restart unless-stopped` | Default is `no` (do not automatically restart after exit). Use a restart policy for services that should be restarted after a failure or Docker restart. |

### Port mapping examples

```sh
# Host port 8080 forwards to port 80 inside the container
docker run --name web -d -p 8080:80 nginx:alpine

# Then open http://localhost:8080
```

`-p 8080:80` means host port `8080` maps to container port `80`. If you omit `-p`, other containers on the same Docker network may still reach the service, but it is not published on a host port. If you omit the host port, as in `-p 80`, Docker chooses an available host port; see it with `docker ps`.

If the host port is already in use, Docker reports a port-allocation error. Choose another host port, for example `-p 8081:80`. To bind only to the local machine rather than all host interfaces, use `-p 127.0.0.1:8080:80`.

### Detached versus attached

```sh
# Detached: terminal returns while the service keeps running
docker run -d --name web -p 8080:80 nginx:alpine

# Attached: output stays in this terminal; useful for learning or debugging
docker run --name web-foreground -p 8081:80 nginx:alpine
```

Use `docker logs -f web` to follow a detached container's output. Pressing `Ctrl+C` while attached sends an interrupt to the container's main process; it may stop the container. To leave an interactive `docker attach` session without stopping it, use the detach key sequence `Ctrl+P`, then `Ctrl+Q`.

## 4. Docker volumes and mounts

### Why use a volume?

A container's writable layer belongs to that container. If you remove the container, files saved only in that layer are removed too. A volume stores data separately, so a replacement container can use the same data. Volumes are useful for databases, uploads, and application files that should survive container replacement.

A volume is not a backup by itself. Important data still needs a backup plan.

### Volume versus bind mount

| Type | Example | Data location and typical use |
|---|---|---|
| Named volume | `site-data:/data` | Docker manages the volume. Good default for persistent container data, such as a database. |
| Anonymous volume | `-v /data` | Docker creates a volume with an automatically generated name. It can persist after the container is removed, so it may need to be identified and cleaned up separately. |
| Bind mount | `$(pwd)/site:/usr/share/nginx/html:ro` | Uses a specific directory or file on the host. Good for local development when host edits should appear in the container. It ties the container to a host path. |

With `-v` syntax, a source before the colon is interpreted as a named volume or host path, depending on its form. `--mount` makes the type explicit and is often easier to review. A container path is the location **inside** the container; a host path is on your computer.

### Create, use, inspect, and remove a named volume

```sh
# Create a named volume
docker volume create demo-data

# Start a short-lived container that writes a file into the volume
docker run --name volume-writer -v demo-data:/data alpine:3.20 \
  sh -c 'echo "This survives container removal" > /data/message.txt'

# The writer exits; read the same file using a different container
docker run --rm -v demo-data:/data alpine:3.20 cat /data/message.txt

# Remove the stopped writer container (the named volume remains)
docker rm volume-writer

# Check the volume details
docker volume inspect demo-data

# When you are certain you no longer need its data, remove the volume
docker volume rm demo-data
```

The `-v demo-data:/data` flag attaches the named volume `demo-data` at `/data` inside each container. The second container reads the same file, demonstrating that the data belongs to the volume, not the first container. Removing `volume-writer` does not delete the named volume; remove it explicitly with `docker volume rm` when its data is no longer needed. Docker will refuse to remove a volume that is still in use.

### Use `--mount` syntax

```sh
docker run --rm \
  --mount type=volume,source=demo-data,target=/data,readonly \
  alpine:3.20 ls -la /data
```

Here `type=volume` identifies a Docker volume, `source=demo-data` is its name, `target=/data` is its path inside the container, and `readonly` prevents this container from writing to it. Omit `readonly` when the container needs to update the volume. A read-only mount protects against writes from this container; it does not protect the data from deletion by Docker volume removal commands.

### Bind mount for local development

```sh
mkdir -p ./site
echo '<h1>Hello from my computer</h1>' > ./site/index.html

docker run --name local-site -d \
  -p 8080:80 \
  --mount type=bind,source="$(pwd)/site",target=/usr/share/nginx/html,readonly \
  nginx:alpine
```

Open `http://localhost:8080`. The web server reads files from the host's `./site` directory. Edit `index.html` on the host and refresh the page to see the change. The `readonly` option means the container can read the files but cannot modify them. Remove the container with `docker stop local-site && docker rm local-site`; the host directory remains because Docker did not create or own it.

### Volume commands

```sh
docker volume create app-data       # Create a named volume
docker volume ls                    # List volumes
docker volume inspect app-data      # Inspect a volume
docker volume rm app-data           # Remove an unused volume
docker volume prune                 # Remove unused anonymous volumes after confirmation
docker volume prune --all           # Also include unused named volumes; review carefully
```

`docker volume prune` affects unused volumes across the Docker host, not just one project. Use `docker volume ls` and inspect what you intend to keep first. Do not use prune as a routine cleanup shortcut when you are unsure whether data is needed.

## 5. Graceful stop versus forceful kill

### `docker stop`: normal shutdown

```sh
docker stop web
```

Use `docker stop` for normal shutdowns, deployments, and cleanup. Docker sends `SIGTERM` to the container's main process and gives it time to finish work, close files, and release resources. The default grace period is 10 seconds on Linux (Windows uses a different default); if the process has not exited when the timeout expires, Docker sends `SIGKILL`.

You can choose a grace period in seconds:

```sh
docker stop --time 30 web
```

This gives the application up to 30 seconds to shut down before Docker forcefully terminates it. A longer timeout helps applications that need time to finish requests or flush data. A shorter timeout makes shutdown faster but increases the chance that in-progress work is interrupted.

### `docker kill`: immediate termination by default

```sh
docker kill web
```

Use `docker kill` only when a container is stuck or you deliberately need immediate termination. By default, Docker sends `SIGKILL`, which cannot be caught or handled: the process does not get its normal cleanup period. This can interrupt writes or leave application-level work incomplete. It stops the container but does **not** remove it; inspect it with `docker ps -a` and remove it separately if desired.

`docker kill` can send another signal if needed, but that is an advanced use. For routine shutdown, use `docker stop` because it allows the application to handle `SIGTERM` first.

### Example: choose the right command

For an ordinary shutdown, allow the application to clean up:

```sh
docker stop --time 20 web
docker ps -a --filter name=web
```

If the container is stuck and you want to bypass the graceful-stop wait, use `docker kill` **instead of** the `docker stop` command above:

```sh
docker kill web
docker ps -a --filter name=web
```

Both commands stop the container; neither removes it. Remove the stopped container only if you no longer need to inspect or restart it:

```sh
docker rm web
```

If you need to keep the stopped container for inspection or restart, do not remove it. Start it again with `docker start web`. A container's named volumes remain available after stop, kill, or container removal; avoid removing volumes unless you intend to delete their data.

## 6. Container lifecycle and troubleshooting commands

```sh
# List running containers
docker ps

# Include stopped containers
docker ps -a

# Start an existing stopped container (does not create a new one)
docker start web

# Stop a running container gracefully
docker stop web

# View logs, or follow new log lines
docker logs web
docker logs -f web

# Run one command inside a running container
docker exec web pwd

# Open a shell (many small images have sh, but not bash)
docker exec -it web /bin/sh

# Inspect configuration and state
docker inspect web

# Remove a stopped container; named volumes are not removed
docker rm web
```

`docker exec` only works while the container is running. Type `exit` to leave the shell; this does not stop the container. If a shell is unavailable, the image may not include one. Minimal or distroless images may intentionally contain no shell or debugging tools.

To copy a file between the host and a container, use `docker cp`:

```sh
# Host file to container
docker cp ./config.json web:/tmp/config.json

# Container file to host
docker cp web:/var/log/app.log ./app.log
```

## 7. A complete small web-server example

Run a web server, inspect it, and clean it up:

```sh
# Run Nginx in the background, give it a stable name, and publish host port 8080
docker run --name web-demo -d -p 8080:80 nginx:alpine

# Confirm it is running and see its port mapping
docker ps

# Visit http://localhost:8080 in a browser

# Follow logs; press Ctrl+C to stop following logs (the container keeps running)
docker logs -f web-demo

# Open a shell in the running container
docker exec -it web-demo /bin/sh
# Inside the container: ls -la /usr/share/nginx/html
# Leave the shell with: exit

# Gracefully stop and then remove the container
docker stop web-demo
docker rm web-demo
```

If you run the same `docker run --name web-demo ...` command again before removing or renaming the original container, Docker reports that the name is already in use. Use `docker start web-demo` to restart the existing container, or remove it first if you truly want to create a new one.

## 8. Common practices and reminders

- Use meaningful container and volume names, such as `api-dev` and `api-data`.
- Use explicit image tags for repeatable runs rather than relying on a moving `latest` tag.
- Prefer named volumes for persistent application data and bind mounts for files you actively edit on the host.
- Use `docker stop` for normal shutdown; reserve `docker kill` for a stuck process or a deliberate immediate stop.
- Check `docker ps -a` before removing a container and `docker volume ls` before removing a volume.
- Avoid putting passwords or tokens directly in shell commands, where they may be saved in shell history or exposed in process listings. Use your project's secret-management approach instead.
- Publish only the ports you need. `-p 8080:80` may listen on all host interfaces; use `-p 127.0.0.1:8080:80` for local-only access.
- Do not use `docker system prune` or volume prune casually; pruning can remove resources or data you meant to keep.
- For a one-off command, `docker run --rm ...` is useful; for a service you want to restart or inspect later, omit `--rm`.
- For the full set of flags and platform-specific details, run `docker <command> --help` or consult the Docker documentation.
