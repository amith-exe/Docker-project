# Docker Compose Complete Notes: Architecture, YAML, Commands, Flags, Labs & Cleanup

Docker Compose is a tool for defining and running multi-container applications as a single **project** using a declarative YAML file (`compose.yaml`). Instead of juggling manual `docker run` flags, networks, and mounts across multiple terminals, you describe the stack once and manage its lifecycle with `docker compose` commands.

- **Scope & Limits:** Compose excels at local development, testing, and self-contained multi-container stacks. For large-scale, multi-node production rollouts, self-healing, and cluster scheduling, teams typically move to an orchestrator like **Kubernetes**.
- **`Dockerfile` vs. `compose.yaml`:** Compose does **not** replace `Dockerfile`. A `Dockerfile` defines how to build *one* image. With Compose, you still write a `Dockerfile` for custom images, while off-the-shelf images (like `caddy`, `nginx`, `redis`, `ghost`) need no `Dockerfile`.
- **Version Control:** Checking `compose.yaml`, any `Dockerfile`s, and static config files (like `Caddyfile` or HTML) into Git lets anyone who clones the repo spin up the exact same environment.

---

## 1. Core Concepts: Services, Projects & Default Networking

### Services
Each container in a Compose stack is declared as a **service** under `services:`. A service specifies either:
- `image:` (a prebuilt image from a registry, such as `caddy`, `nginx`, `redis`, `ghost`), or
- `build:` (instructions to build an image from a local `Dockerfile`).

### Projects & Resource Naming
Compose groups containers, networks, and volumes into a **project**.
- **Default name:** The folder name containing `compose.yaml` (e.g., `caddy-compose` or `ghost-compose`).
- **Override options:** Top-level `name:` inside `compose.yaml`, or `-p <name>` / `--project-name <name>` on the CLI.
- **Why it matters:**
  1. **Prefixing prevents collisions:** Containers get names like `caddy-compose-caddy1-1`, networks get `caddy-compose_default`, and named volumes get `ghost-compose_ghost-data`.
  2. **Command scoping:** `docker compose ps`, `logs`, `stop`, and `down` act only on the current project without disturbing other stacks.

### Default Network & Service Discovery
When you bring up a project, Compose automatically creates a bridge network named `<project>_default`.
- All services on that network can reach each other by **service name** (e.g., `caddy1:80`, `caddy2:80`) without manually running `docker network create`.
- Omitting `ports:` on backend/upstream services keeps them **internal only**—unreachable from the host machine directly, while still accessible to a reverse proxy or load balancer on the same network.

```mermaid
flowchart LR
    Host["Host / Browser\nlocalhost:8880"] -->|published port 8880:80| LB["load-balancer\n(caddy)"]
    subgraph Net["caddy-compose_default (bridge)"]
        LB -->|round_robin -> caddy1:80| C1["caddy1\n(no host ports)"]
        LB -->|round_robin -> caddy2:80| C2["caddy2\n(no host ports)"]
    end
```

---

## 2. Commands & Flags Reference (What Every Flag Does)

| Command | Flag / Form | What It Does |
| :--- | :--- | :--- |
| `docker compose version` | — | Verifies Compose is installed and prints `Docker Compose version vN.N.N` (requires Docker daemon running). |
| `docker compose up` | *(foreground)* | Pulls/builds images, creates `<project>_default` network & volumes, and starts containers with live logs in the terminal. `Ctrl+C` stops the stack. |
| `docker compose up -d` | `-d`, `--detach` | Starts the stack in the **background** and returns the shell prompt immediately. |
| `docker compose up -d --build` | `--build` | Forces rebuilding images for services with a `build:` key before recreating/starting containers. |
| `docker compose -p <name> up -d` | `-p`, `--project-name` | Overrides the project name for prefixing and scoping. |
| `docker compose build` | — | Rebuilds images **without** creating or recreating containers (good for verifying a build while current containers stay up). |
| `docker compose ps` | *(running only)* | Lists running containers, status, and published ports for the **current project** only. |
| `docker compose ps -a` | `-a`, `--all` | Lists all containers in the current project, including stopped (`Exited`) containers. |
| `docker compose ls` | — | Lists all active Compose projects across the entire machine from any directory. |
| `docker network ls` | — | Lists Docker networks, including `<project>_default`. |
| `docker volume ls` | — | Lists Docker volumes, including `<project>_<volume-name>`. |
| `docker compose logs [svc]` | *(all/one)* | Dumps stdout/stderr for all project services (prefixed by service name) or a single named service. |
| `docker compose logs -n 20 [svc]` | `-n`, `--tail <N>` | Shows only the last `N` log lines (e.g., after a `500` error). |
| `docker compose logs -t [svc]` | `-t`, `--timestamps` | Prepends timestamps to each log entry for troubleshooting. |
| `docker compose logs -f [svc]` | `-f`, `--follow` | Streams logs continuously until `Ctrl+C`. |
| `docker compose restart [svc]` | — | Stops and starts a container **without recreating it**. Re-reads bind-mounted files (like `Caddyfile`), but does **not** apply `compose.yaml` edits or image rebuilds. |
| `docker compose stop` | — | Stops running project containers (`Exited`) while keeping containers and `<project>_default` intact. |
| `docker compose start` | — | Resumes previously stopped containers with the same IDs. |
| `docker compose down` | — | Stops and **removes** project containers and `<project>_default`. Keeps named volumes, cached images, and host files. |
| `docker compose down --volumes` | `-v`, `--volumes` | Same as `down`, **plus deletes named volumes** declared in `compose.yaml` and anonymous volumes attached to services. |
| `docker images -f dangling=true` | `-f`, `--filter` | Lists untagged `<none>` images left behind by rebuilds. |
| `docker system prune` | *(default)* | Removes stopped containers, unused networks, dangling (`<none>`) images, and dangling build cache. Leaves tagged images and all volumes untouched. |
| `docker system prune -a` | `-a`, `--all` | Removes everything in default prune **plus** all unused images (even tagged) and all unused build cache. Still keeps volumes. |
| `docker system prune --volumes` | `--volumes` | Default prune **plus** unused anonymous volumes (does **not** remove named volumes). |
| `docker volume prune` | *(unused anon)* | Removes only unused anonymous volumes. |
| `docker volume prune -a` | `-a`, `--all` | Removes **all** unused volumes (both named and anonymous). |

---

## 3. Project Lifecycle Comparison

| Command | Containers | Default Network | Cached Images | Named Volumes | Host Files |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`up`** | Creates & starts | Creates | Pulls/builds if missing | Creates/reuses | Untouched |
| **`stop`** | Stops (keeps `Exited`) | Keeps | Keeps | Keeps | Untouched |
| **`start`** | Resumes stopped (same IDs) | Uses existing | Uses existing | Uses existing | Untouched |
| **`down`** | Stops & removes | Removes | Keeps | **Keeps** | Untouched |
| **`down --volumes` (`-v`)** | Stops & removes | Removes | Keeps | **Deletes** (named + anon) | Untouched |

Key takeaways:
- `stop` pauses; `down` destroys containers and the default network (so `start` no longer works—you must run `up` again for fresh container IDs).
- Neither `stop` nor `down` (even with `-v`) deletes host files (`compose.yaml`, `Caddyfile`, HTML, source code) or affects other Compose projects.
- Avoid making `-v` a reflex on `down` because deleting named volumes permanently erases database/app state.

---

## 4. Storage: Bind Mounts vs. Named Volumes

| Aspect | Bind Mount | Named Volume |
| :--- | :--- | :--- |
| **Syntax (left of `:`)** | Explicit path: `./Caddyfile` or `/etc/app/config` | Bare name: `pg-data`, `ghost-data` |
| **Top-level `volumes:` entry?** | No | **Required** (missing declaration causes `docker compose up` to fail immediately) |
| **Best use case** | Repo configs, source files, static assets (`Caddyfile`, `index.html`) | Stateful runtime data (databases, CMS content, uploads) |
| **Missing host path behavior** | Docker may create an empty directory silently | Fails fast if undeclared; otherwise creates/reuses managed volume |
| **Survives `docker compose down`?** | Yes (host file untouched) | Yes |
| **Removed by `down --volumes`?** | No | **Yes** |

---

## 5. Configuration, Overrides & Secrets

- **Build integration:** Use `build: .` when `Dockerfile` is next to `compose.yaml`, `build: ./api` for a subdirectory, or an expanded `context:` + `dockerfile:` mapping for custom filenames like `Dockerfile.dev`.
- **Environment precedence:** Values in `compose.yaml` (`environment:`) **override** `ENV` defaults baked into a `Dockerfile` (just like `docker run -e`). Changing `environment:` and running `docker compose up -d` recreates the container **without rebuilding** the image.
- **Secrets (`env_file`):** Keep API keys, credentials, and DB passwords out of `Dockerfile` and Git-tracked `compose.yaml`. Store them in a gitignored `.env` file and load them with `env_file: .env`.

---

## 6. Change-to-Command Cheat Sheet

| What Changed | Command | Why |
| :--- | :--- | :--- |
| `compose.yaml` (ports, `environment`, `volumes`, `image`) | `docker compose up -d` | Detects spec diff and recreates affected container(s). |
| Bind-mounted file (e.g., `Caddyfile`) | `docker compose restart <service>` | Restarts container so the process re-reads the mounted file without recreating. |
| `Dockerfile` or app code baked into the image (e.g., `main.go`) | `docker compose up -d --build` | Forces image rebuild before recreating; plain `up -d` or `restart` reuses cached image. |
| Pre-check a new build without replacing live container | `docker compose build` | Compiles/builds new image in cache first. |

---

## 7. Complete Worked Examples & Labs

### 7.1 Basic Two-Service Example (`web` + `cache`)
```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
  cache:
    image: redis
```

### 7.2 Caddy Stack + Round-Robin Load Balancer & Access Logs (`caddy-compose`)

**`compose.yaml`**
```yaml
services:
  caddy1:
    image: caddy
    volumes:
      - ./index1.html:/usr/share/caddy/index.html

  caddy2:
    image: caddy
    volumes:
      - ./index2.html:/usr/share/caddy/index.html

  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```

**`Caddyfile`**
```caddyfile
:80

log
reverse_proxy caddy1:80 caddy2:80 {
  lb_policy round_robin
}
```

**Workflow**
```sh
mkdir -p caddy-compose && cd caddy-compose
docker compose version

# Initial two-caddy setup (before moving ports to load-balancer):
# docker compose up          # Foreground (Ctrl+C stops)
# docker compose up -d       # Detached background mode

# After adding load-balancer and removing ports from caddy1/caddy2:
docker compose up -d
curl http://localhost:8880   # Alternates between Caddy 1 and Caddy 2
docker compose ps            # Only load-balancer publishes 8880
docker compose ls            # Shows caddy-compose
docker network ls            # Shows caddy-compose_default

# After adding `log` to Caddyfile:
docker compose restart load-balancer
curl http://localhost:8880
docker compose logs -n 20 -t -f load-balancer   # JSON "handled request" lines

# Teardown:
docker compose stop
docker compose ps -a
docker compose down
```

### 7.3 Building a Custom Go Server, Overriding `ENV` & Rebuilding (`goserver`)

**`compose.yaml`**
```yaml
services:
  server:
    build: .
    ports:
      - "8992:8992"
    environment:
      PORT: "8992"
    # env_file: .env
```

**Workflow**
```sh
cd goserver
docker compose up -d              # Builds image from Dockerfile, overrides ENV PORT to 8992
curl http://localhost:8992

# After editing main.go (e.g. adding <p>Running with Docker Compose!</p>):
docker compose up -d              # Still shows old response (cached image reused)
docker compose up -d --build      # Rebuilds via builder stage & recreates container
curl http://localhost:8992

docker compose down
```

### 7.4 Named Volumes, Persistence & Full Cleanup (`ghost-compose`)

**`compose.yaml`**
```yaml
services:
  ghost:
    image: ghost
    ports:
      - "3001:2368"
    environment:
      NODE_ENV: development
      url: http://localhost:3001
      database__connection__filename: /var/lib/ghost/content/data/ghost-dev.db
    volumes:
      - ghost-data:/var/lib/ghost/content

volumes:
  ghost-data:
```

**Workflow**
```sh
mkdir -p ghost-compose && cd ghost-compose
docker compose up -d
docker compose logs -f ghost      # Wait until Ghost finishes booting
docker volume ls                  # Verify ghost-compose_ghost-data exists

# Complete setup at http://localhost:3001/ghost/#/setup, then test persistence:
docker compose down               # Removes container & network, keeps ghost-compose_ghost-data
docker volume ls                  # ghost-compose_ghost-data still present
docker compose up -d              # Data persists at http://localhost:3001

# Full cleanup + dangling image prune:
docker compose down --volumes     # Deletes ghost-compose_ghost-data
docker compose ps -a
docker network ls
docker volume ls
docker compose ls                 # Confirm caddy-compose, goserver, ghost-compose are all down
docker images -f dangling=true
docker system prune                # Removes <none> images, keeps tagged images like caddy/ghost
docker images -f dangling=true
docker images
```
