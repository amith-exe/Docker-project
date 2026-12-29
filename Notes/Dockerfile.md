# Dockerfile Complete Reference Notes: Syntax, Internals, Templates & Multi-Stage Builds

A **Dockerfile** is a plain-text build recipe (named `Dockerfile`, capital `D`, no extension) that Docker reads top-to-bottom to assemble an immutable **Docker image**. Every instruction modifies a build context, creates or reuses a cached layer, or writes runtime metadata that `docker run` / `docker compose` later uses.

---

## 1. How a Dockerfile Works Under the Hood

### Build Context & Daemon Flow
When you run `docker build -t app:1.0 .`:
1. Docker packages your **build context** (the `.` directory, excluding `.dockerignore`) and sends it to the Docker daemon.
2. Docker executes instructions sequentially from top to bottom.
3. Most instructions produce a **read-only layer** (except metadata-only instructions like `ENV`, `WORKDIR`, `EXPOSE`, `USER`, `CMD`, and `ENTRYPOINT`).
4. **Layer caching:** If an instruction and its inputs (including checksums of `COPY`ed files) match a previous build, Docker reuses the cached layer. Once one layer misses cache, subsequent dependent layers rebuild.

```mermaid
flowchart TD
    Ctx["Build Context (., minus .dockerignore)"] --> Daemon["Docker Daemon"]
    Daemon --> I1["FROM (base layers)"]
    I1 --> I2["ENV / WORKDIR (metadata + dir)"]
    I2 --> I3["COPY (checksummed layer)"]
    I3 --> I4["RUN (command layer)"]
    I4 --> I5["CMD / ENTRYPOINT (startup metadata)"]
    I5 --> Img["Immutable Image (name:tag)"]
```

### Immutability Rule
Images cannot be edited in place. Changing code or a `Dockerfile` creates a **new** image; old containers keep running the old image until recreated.

---

## 2. Every Core Dockerfile Instruction Explained

| Instruction | Category | When It Runs | What It Does & How It Works | Key Details & Gotchas |
| :--- | :--- | :--- | :--- | :--- |
| **`FROM <image>[:<tag>] [AS <name>]`** | Layer | Build time | Sets the starting image and named stage alias for multi-stage builds. | Must be the first non-comment instruction (except optional `ARG` before `FROM`). Pin versions/digests in real builds. |
| **`ENV KEY=VALUE`** | Metadata | Build + Runtime | Sets environment variables inside the image and in every container launched from it. | Available to later `RUN` steps and your app at runtime. Override secrets/config via Compose or `.env` rather than hardcoding secrets. |
| **`WORKDIR <path>`** | Metadata + Dir | Build + Runtime | Sets the current directory for subsequent `RUN`, `COPY`, `ADD`, `CMD`, and `ENTRYPOINT`. | Equivalent to `mkdir -p` + `cd` inside the container. Prefer over `RUN cd ...`, which does not persist across lines. |
| **`COPY [--from=<stage>] <src>... <dst>`** | Layer | Build time | Copies files/folders from the **host build context** (or a prior build stage) into the image. | Unlike `RUN cp`, source paths come from the build context, not the container's own filesystem. Trailing slashes matter for directories. |
| **`RUN <cmd>`** | Layer | Build time | Executes a command inside the container filesystem and commits the result as a new layer. | Shell form (`RUN apt-get ...`) invokes `/bin/sh -c`; exec form (`RUN ["..."]`) skips the shell. Chain package install + cache cleanup in one `RUN`. |
| **`ARG <name>[=<default>]`** | Build metadata | Build time only | Defines build-time variables passed via `--build-arg KEY=val`. | **Not** persisted in the final image's runtime `ENV` (unless copied into `ENV`). Do not pass secrets via `ARG`—they stay in image history. |
| **`EXPOSE <port>[/tcp\|/udp]`** | Metadata | Build time | Documents which port the app listens on inside the container. | Does **not** publish ports to the host by itself (`-p` / `ports:` still does that). |
| **`USER <name\|uid>[:<group\|gid>]`** | Metadata | Runtime + later `RUN` | Switches the active user for subsequent instructions and container execution. | Avoid running production apps as `root` when possible; verify write permissions on `WORKDIR` and volumes. |
| **`ENTRYPOINT ["exec", ...]`** | Metadata | Container start | Configures the main executable that always runs when the container starts. | Extra `docker run` arguments are appended to `ENTRYPOINT` rather than replacing it. |
| **`CMD ["arg1", ...]`** | Metadata | Container start | Provides default arguments to `ENTRYPOINT`, or the default command if no `ENTRYPOINT` is set. | Overridden completely if you pass a command at the end of `docker run <image> <cmd>`. |

### `RUN` vs. `ENTRYPOINT` vs. `CMD`
- **`RUN`:** Bakes changes into a layer during `docker build`.
- **`ENTRYPOINT`:** Fixes the container's identity/binary (`["node"]` or `["/bin/goserver"]`).
- **`CMD`:** Supplies default flags/scripts (`["server.js"]` or `["--port", "8080"]`).

---

## 3. General Reusable Dockerfile Templates

### 3.1 General Single-Stage Template (Simple Scripts / Direct Runtime)
```dockerfile
# 1. Choose a pinned runtime base image
FROM <runtime-image>:<tag>

# 2. Set build-time metadata (optional)
ARG APP_VERSION=dev

# 3. Set working directory inside the container
WORKDIR /app

# 4. Copy dependency manifests first so dependency layers stay cached
COPY <manifest-files> ./

# 5. Install dependencies and clean package caches in one layer
RUN <install-deps-command>

# 6. Copy only required application files (use .dockerignore for junk/secrets)
COPY <app-source-dir>/ ./<app-source-dir>/

# 7. Set non-sensitive defaults and document container port
ENV APP_VERSION=${APP_VERSION}
EXPOSE <port>

# 8. Drop root privileges if the base image provides a non-root user
USER <non-root-user>

# 9. Define container startup behavior
ENTRYPOINT ["<binary-or-interpreter>"]
CMD ["<default-args>"]
```

### 3.2 General Multi-Stage Template (Build/Compile -> Clean Runtime)
```dockerfile
# --- Stage 1: Builder (compilers, bundlers, devDependencies, headers) ---
FROM <toolchain-image>:<tag> AS builder
WORKDIR /src

COPY <manifest-files> ./
RUN <fetch-or-install-build-deps>

COPY . .
RUN <compile-or-bundle-command>

# --- Stage 2: Runtime (minimal footprint, no build toolchain) ---
FROM <runtime-or-scratch-image> AS runtime
WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder <built-artifact-or-venv> <destination-path>

EXPOSE <port>
CMD ["<runtime-command>"]
```

---

## 4. What Multi-Stage Builds Are (And Why Interpreted Languages Use Them)

A **multi-stage build** uses multiple `FROM` instructions inside one `Dockerfile`. Each `FROM` starts a fresh stage, and `COPY --from=<stage>` pulls only the exact artifacts you need into the final image.

### Why It Is Not Only for Compiled Languages
- **Compiled languages (Go, Rust, C++):** Drop compilers, source code, and build caches; optionally ship a static binary in `FROM scratch`.
- **Interpreted / transpiled languages (Python, Node.js/TypeScript, PHP):** Drop `gcc`/build headers, `devDependencies`, bundlers, test suites, and raw TypeScript sources while keeping only the runtime, production packages, and built output.
- **When to skip it:** Tiny scripts with no build step, no native C extensions, and no dev-only bloat can stay single-stage.

---

## 5. Complete Examples: Go, Python, and Node.js

### 5.1 Go Example (Multi-Stage + Static Binary in `FROM scratch`)
Why it works: `CGO_ENABLED=0` produces a statically linked Linux binary that needs no OS shell, shared libraries, or `apt` packages at runtime.

```dockerfile
# Stage 1: Compile Go binary with cgo disabled for static linking
FROM golang:1.23-alpine AS builder
WORKDIR /src

# Cache Go module downloads separately from source edits
COPY go.mod go.sum* ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/goserver .

# Stage 2: Empty base image containing ONLY the compiled binary
FROM scratch AS runtime
WORKDIR /app

ENV PORT=8991
COPY --from=builder /out/goserver /app/goserver

EXPOSE 8991
ENTRYPOINT ["/app/goserver"]
```
- **Caveat:** `FROM scratch` has no `/bin/sh` or CA certificates; if your Go app makes HTTPS calls, copy `ca-certificates` or use a distroless/Alpine runtime stage.

### 5.2 Python Example (Multi-Stage with Virtualenv & C-Extension Isolation)
Why it works: Stage 1 installs compilers/headers (`gcc`, `libpq-dev`) to build wheels into `/opt/venv`. Stage 2 copies only `/opt/venv` and app code, leaving compilers out of the final image.

```dockerfile
# Stage 1: Build dependencies & wheels inside an isolated virtualenv
FROM python:3.12-slim AS builder
WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

RUN apt-get update && apt-get install -y --no-install-recommends \
        gcc \
        libpq-dev \
    && rm -rf /var/lib/apt/lists/*

RUN python -m venv /opt/venv
COPY requirements.txt ./
RUN /opt/venv/bin/pip install -r requirements.txt

# Stage 2: Clean runtime image without compilers or apt lists
FROM python:3.12-slim AS runtime
WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH" \
    PORT=8000

COPY --from=builder /opt/venv /opt/venv
COPY app/ ./app/

EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app.main:app"]
```

### 5.3 Node.js Example (Multi-Stage for TypeScript / Bundled Web App)
Why it works: Stage 1 installs all dependencies (including `devDependencies`) and compiles/bundles (`npm run build`). Stage 2 installs only production dependencies (`npm ci --omit=dev`) and copies the compiled output.

```dockerfile
# Stage 1: Install all deps (including devDependencies) and build artifacts
FROM node:22-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Stage 2: Production runtime with only production deps and built output
FROM node:22-alpine AS runtime
WORKDIR /app

ENV NODE_ENV=production \
    PORT=3000

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

EXPOSE 3000
USER node
CMD ["node", "dist/server.js"]
```

---

## 6. Essential `.dockerignore` & Build Commands

### `.dockerignore` (Prevents Cache Busting & Leaks)
```gitignore
node_modules
dist
.git
.env
*.log
__pycache__
.venv
```

### Build, Inspect & Cleanup Commands
```sh
# Build with tag (and optional target stage or build arg)
docker build -t my-app:1.0 .
docker build --target runtime -t my-app:runtime .
docker build --build-arg APP_VERSION=1.0 -t my-app:1.0 .

# Build using a non-default Dockerfile name
docker build -f Dockerfile.py -t bookbot:latest .

# Inspect layers, history, and image size
docker image ls my-app
docker history my-app:1.0

# Run, debug, and clean up
docker run --rm -p 3000:3000 my-app:1.0
docker rm -f <container_name_or_id>
docker rmi my-app:1.0
```
