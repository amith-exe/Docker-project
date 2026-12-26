# Docker Commands Reference, Commented Lookup Session & Project Rules

## 1. Quick Command Lookup

| Command | What It Does | Key Flags / Notes |
| :--- | :--- | :--- |
| `docker help` / `docker --help` | Displays CLI help and subcommands | Quick syntax reference in terminal |
| `docker build` | Builds an image from a `Dockerfile` | Creates a read-only image template |
| `docker pull <image>[:tag]` | Downloads an image from a registry (e.g., Docker Hub) | Defaults to `:latest` if tag is omitted |
| `docker run [options] <image>` | Creates and starts a new container from an image | `-d` detached, `-p host:container` port forward, `-e KEY=VAL` env var, `-v vol:/path` volume |
| `docker ps` | Lists currently **running** containers | Shows container ID, image, status, and ports |
| `docker ps -a` | Lists **all** containers (running and stopped) | Use before cleaning up old containers |
| `docker stop <id_or_name>` | Gracefully stops a running container (`SIGTERM`) | Preferred default way to stop containers |
| `docker kill <id_or_name>` | Forcefully stops a running container (`SIGKILL`) | Last resort if a container won't stop cleanly |
| `docker rm <id_or_name>` | Removes a **stopped** container | Stop first (or use `-f` if forced) |
| `docker volume create <name>` | Creates a named persistent volume | Stored outside container writable layers |
| `docker volume ls` | Lists existing volumes | Check volume names before/after cleanup |
| `docker volume inspect <name>` | Shows metadata and host details for a volume | Useful for inspecting volume configuration |
| `docker volume rm <name>` | Deletes an unused volume | Stop/remove containers using it first |
| `docker exec <id> <cmd>` | Runs a command inside a **running** container | Add `-it` and `/bin/sh` for an interactive shell |

## 2. Step-by-Step Command Walkthroughs

### Example A: Run, Exec, Netstat, Shell In & Stop
1. Start detached and forward host port `8965` to container port `80`:
   `docker run -d -p 8965:80 docker/getting-started:latest`
2. Find the container ID:
   `docker ps`
3. Run commands inside the running container (`ls`, create a test file, and check listening ports on port `80`):
   `docker exec <CONTAINER_ID> ls`
   `docker exec <CONTAINER_ID> touch hacker.log`
   `docker exec <CONTAINER_ID> netstat -ltnp`
4. Open an interactive shell (`-i` interactive + `-t` TTY + `/bin/sh`):
   `docker exec -it <CONTAINER_ID> /bin/sh`
   Inside the shell, you can check `/usr/share/nginx/html` (and `/tutorial`), edit files, and run `exit` to leave.
5. Stop and remove the container:
   `docker stop <CONTAINER_ID>`
   `docker rm <CONTAINER_ID>`

### Open an Interactive Terminal Inside a Container
An interactive terminal lets you type commands directly inside a container. The container must be **running** before you use `docker exec`.

1. Find the container name or ID:
   `docker ps`
2. Start a shell in the running container:
   `docker exec -it <CONTAINER_NAME_OR_ID> /bin/sh`
   If the image includes Bash, you can use `docker exec -it <CONTAINER_NAME_OR_ID> /bin/bash` instead.
3. Run commands at the container's prompt, for example:
   `pwd`
   `ls -la`
4. Type `exit` to close the shell. This exits the interactive session, but does **not** stop the container.

The `-i` flag keeps standard input open so you can type, and `-t` allocates a terminal so the shell behaves interactively. Many small images do not include Bash; use `/bin/sh` when `/bin/bash` is unavailable. If the container is stopped, start it first with `docker start <CONTAINER_NAME_OR_ID>`, then run `docker exec`.

To create a temporary Ubuntu container and open a terminal in it in one command:

```sh
docker run --rm -it --name ubuntu-shell ubuntu:24.04 bash
```

You will land at a shell prompt inside the container. Try `whoami` or `ls /`, then run `exit`; `--rm` removes the container after you leave.

### Example B: Stateful App (`ghost`) with Env Vars & Named Volume
1. Create a volume and pull the image:
   `docker volume create ghost-vol`
   `docker pull ghost`
2. Run Ghost with environment variables, port mapping (`3001:2368`), and volume mount (`/var/lib/ghost/content`):
   `docker run -d -e NODE_ENV=development -e url=http://localhost:3001 -e database__connection__filename=/var/lib/ghost/content/data/ghost-dev.db -p 3001:2368 -v ghost-vol:/var/lib/ghost/content ghost`
3. Stop and remove the container, then start a new container with the same `-v ghost-vol:/var/lib/ghost/content` flag to confirm data persists:
   `docker stop <CONTAINER_ID>`
   `docker rm <CONTAINER_ID>`
   `docker run -d -e NODE_ENV=development -e url=http://localhost:3001 -e database__connection__filename=/var/lib/ghost/content/data/ghost-dev.db -p 3001:2368 -v ghost-vol:/var/lib/ghost/content ghost`
4. Clean up container and volume when finished:
   `docker stop <CONTAINER_ID>`
   `docker rm <CONTAINER_ID>`
   `docker volume rm ghost-vol`

## 3. Separate Session: Commented Commands for Fast Lookup & Explanation
Keep a second terminal tab, scratch file, or cheat-sheet session open with `#` shell comments right above each command. Because `#` starts a comment in POSIX/Bash/Zsh shells, you can read the explanation and copy-paste the command cleanly without re-reading prose:

```sh
# Pull an image from Docker Hub (defaults to :latest tag)
docker pull docker/getting-started:latest

# Run in background (-d) and map host port 8965 -> container port 80 (-p)
docker run -d -p 8965:80 docker/getting-started:latest

# List running containers (add -a to include stopped containers)
docker ps
docker ps -a

# Run a single command inside a running container & inspect port 80 listeners
docker exec <CONTAINER_ID> ls
docker exec <CONTAINER_ID> netstat -ltnp

# Open an interactive shell (-it) inside a running container; type `exit` to leave
docker exec -it <CONTAINER_ID> /bin/sh

# Gracefully stop (SIGTERM), force-stop if needed (SIGKILL), and remove a container
docker stop <CONTAINER_ID>
docker kill <CONTAINER_ID>
docker rm <CONTAINER_ID>

# Create, list, inspect, and remove a named volume for persistent data
docker volume create ghost-vol
docker volume ls
docker volume inspect ghost-vol
docker volume rm ghost-vol
```

## 4. Follow-Up Commands for Detached Containers
A container started with `-d` runs in the background, so use these follow-up commands from another terminal session.

```sh
# View the container's recent combined stdout/stderr output
# Replace <name_or_id> with a container name or ID
docker logs <name_or_id>

# Follow live stdout/stderr output until you press Ctrl+C
docker logs -f <name_or_id>

# Attach the terminal to the container's foreground process
docker attach <name_or_id>

# Gracefully stop the container with SIGTERM
docker stop <name_or_id>
```

### Examples

```sh
# View logs from a container named web-server
docker logs web-server

# Follow logs from container ID abc123def456 in real time
docker logs -f abc123def456

# Attach to the web-server container; detach with Ctrl+P, Ctrl+Q
docker attach web-server

# Stop the web-server container
docker stop web-server

# Stop and then remove the container
docker stop web-server
docker rm web-server
```
