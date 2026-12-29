# Developing With Docker: Complete Multi-Container Workflow, Networking & Persistence Guide

---

## 1. Big Picture & Why Real Development Uses This Pattern

In real-world software engineering, you rarely want to install every database, cache, message broker, and admin GUI directly onto your host operating system (Windows, macOS, Ubuntu, or Fedora). Installing them directly causes:
- **Version conflicts:** Project A needs PostgreSQL 14 while Project B needs PostgreSQL 16.
- **OS clutter:** Background daemons eat RAM and leave scattered config files and services running even when you aren't coding.
- **Onboarding friction:** Every teammate has to follow a 10-page setup guide just to boot the database.

The **hybrid local-development workflow** solves this cleanly:
1. **Keep your app stateless first (or run it locally for fast reloads):** A simple HTML/JS frontend + Node.js backend (`index.html`, client JS, server on port `3000`) renders a user-profile edit form. Edits vanish on refresh because nothing persists them yet.
2. **Containerize the infrastructure:** Run **MongoDB** (the database) and **Mongo Express** (a web-based GUI for viewing collections and documents) inside Docker containers attached to a shared user-defined network.
3. **Bridge the host app to the containerized database:** The host-side Node.js app connects through MongoDB's published host port (`localhost:27017`) using the configured credentials.
4. **Target end state (full containerization):** Package the Node.js app itself into a Docker image and attach it to the same Docker network. Once containerized, all internal services talk by **Docker DNS container name**, and only the user-facing app and optional dev UIs publish ports to the host.

---

## 2. Architecture & Network Topology

### Phase A: Hybrid Setup (Host App + Containerized Database & Admin UI)
```mermaid
flowchart LR
    Browser["Browser (Host)"] -->|http://localhost:3000| Node["Node.js App (Host)"]
    Browser -->|http://localhost:8081| ME["mongo-express (Container :8081)"]
    Node -->|mongodb://admin:password@localhost:27017| PortMap["Host Port 27017 -> Container 27017"]

    subgraph DockNet["Custom Docker Network (mongo-network)"]
        PortMap --> Mongo["mongodb (Container :27017)"]
        ME -->|Docker DNS: mongodb:27017| Mongo
    end
```

### Phase B: Fully Containerized Target State
```mermaid
flowchart LR
    Browser["Browser (Host)"] -->|http://localhost:3000| App["Node.js App (Container :3000)"]
    Browser -->|http://localhost:8081| ME["mongo-express (Container :8081)"]

    subgraph DockNet["Custom Docker Network (mongo-network)"]
        App -->|Docker DNS: mongodb:27017| Mongo["mongodb (Container :27017)"]
        ME -->|Docker DNS: mongodb:27017| Mongo
    end
```

**Why this separation matters:**
- **Host-to-Container traffic** crosses the host boundary, so it **must** use a published port (`-p HOST:CONTAINER`) and `localhost` (or `127.0.0.1`).
- **Container-to-Container traffic** stays inside the private user-defined bridge network, so it resolves by **container name** (`mongodb`) and does **not** require `-p`.

---

## 3. End-to-End Execution Flow

```mermaid
sequenceDiagram
    participant Dev as Developer / CLI
    participant Docker as Docker Engine
    participant Mongo as mongodb Container
    participant ME as mongo-express Container
    participant Node as Node.js (Host)

    Dev->>Docker: docker network create mongo-network
    Dev->>Docker: docker run -d --name mongodb --network mongo-network -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=... mongo
    Dev->>Docker: docker run -d --name mongo-express --network mongo-network -p 8081:8081 -e ME_CONFIG_MONGODB_SERVER=mongodb mongo-express
    Docker-->>ME: Embedded DNS maps "mongodb" -> container IP
    Dev->>ME: Open http://localhost:8081 -> create DB & "users" collection
    Node->>Mongo: Connect via localhost:27017 (GET / POST profile updates)
    Dev->>Docker: docker logs / --tail / -f to inspect connections & metadata
```

---

## 4. Deep-Dive Walkthrough of Every Command & Comment

### Step 1: Pull Official Images & Create a Dedicated Network

```sh
# Download the official MongoDB database image from Docker Hub to your local machine
docker pull mongo

# Download the official Mongo Express web UI image for browsing MongoDB data
docker pull mongo-express

# List all Docker networks that currently exist (default bridge, host, none)
docker network ls

# Create an isolated, user-defined bridge network with built-in DNS resolution
docker network create mongo-network

# Verify that "mongo-network" now appears in the network list
docker network ls
```

#### Why it is done like this
- **`docker pull`:** Fetches immutable image layers into your local cache so `docker run` starts immediately without downloading during container creation.
- **Why create a custom network instead of using the default `bridge`?** Docker's legacy default `bridge` network does **not** provide automatic name-based DNS between containers. Creating `mongo-network` enables Docker's embedded DNS server so `mongo-express` can connect to `mongodb` by name even if the container's internal IP changes after a restart or recreate.

---

### Step 2: Start the MongoDB Container With Credentials & Port Publishing

```sh
docker run -d \
  # Assign a stable, human-readable name (also becomes its DNS hostname on mongo-network)
  --name mongodb \
  # Attach this container to the custom DNS-enabled network
  --network mongo-network \
  # Forward host port 27017 to container port 27017 (required for host-side Node.js)
  -p 27017:27017 \
  # Set the initial root admin username on first database startup
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  # Set the initial root admin password on first database startup
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  # The image name to instantiate
  mongo

# Print startup logs to verify MongoDB initialized and is waiting for connections on 27017
docker logs mongodb
```

*(Note: When running this in a real shell, remove the `#` comment lines between backslash `\` continuations—Bash treats `#` after a newline as breaking the multi-line command.)*

#### Clean Copy-Paste Version (No Inline Comments Breaking `\`)
```sh
docker run -d \
  --name mongodb \
  --network mongo-network \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  mongo
```

#### Every Flag Explained
- **`-d` (`--detach`):** Runs the container in the background and returns your shell prompt immediately. Without `-d`, your terminal stays attached to MongoDB's stdout until you stop it.
- **`--name mongodb`:** Without this, Docker assigns a random name (like `quirky_turing`). Giving it `mongodb` makes logs, cleanup, and DNS lookups predictable.
- **`--network mongo-network`:** Connects the container's `net` namespace to `mongo-network`.
- **`-p 27017:27017`:** Publishes TCP port `27017` from the container to `27017` on the host. Once the Node.js app is also containerized on `mongo-network`, you can drop `-p 27017:27017` (or bind it to `127.0.0.1:27017:27017` for local-only debugging).
- **`-e KEY=VALUE`:** Injects environment variables into the container at runtime. The official `mongo` image entrypoint reads `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD` **only when initializing an empty data directory**.

---

### Step 3: Start Mongo Express Connected via Container Name

```sh
docker run -d \
  --name mongo-express \
  --network mongo-network \
  -p 8081:8081 \
  -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \
  -e ME_CONFIG_MONGODB_SERVER=mongodb \
  mongo-express
```

#### What Each Line Does & Why
- **`--network mongo-network`:** Places `mongo-express` on the **exact same** network as `mongodb`. If you forget this flag, `ME_CONFIG_MONGODB_SERVER=mongodb` fails DNS lookup because the two containers live in separate networks.
- **`-p 8081:8081`:** Exposes the Mongo Express web UI so your host browser can open `http://localhost:8081`.
- **`ME_CONFIG_MONGODB_ADMINUSERNAME` / `PASSWORD`:** Must match the credentials you passed to the `mongodb` container so Mongo Express can authenticate.
- **`ME_CONFIG_MONGODB_SERVER=mongodb`:** Tells Mongo Express **where** to find MongoDB. Because they share `mongo-network`, Docker's embedded DNS resolves `mongodb` directly to the database container's current IP.

#### Verify Connectivity With Logs
```sh
# Confirm Mongo Express reports "Database connected" and listens on 8081
docker logs mongo-express
```

---

### Step 4: Initialize the Database & Connect the Host Application
1. Open `http://localhost:8081` in your browser.
2. Create a database (e.g., `user-account`) and inside it create a collection named `users` (a collection in MongoDB is analogous to a table in SQL).
3. In the Node.js backend, configure the MongoDB client URI pointing to `localhost:27017` with your configured credentials:
   ```text
   mongodb://admin:password@localhost:27017
   ```
4. Wire the routes:
   - **`GET` route:** Connects to `user-account`, reads from `users`, and returns the profile JSON to populate the UI.
   - **`POST` / update route:** Connects to `user-account` and inserts or updates the user document in `users`.
5. Edit the profile in the browser, save it, and refresh the page—data now persists because it lives inside the MongoDB container rather than browser memory.

> **Production / security caveat:** Hardcoding root/admin credentials directly in source code or connection strings is only suitable for quick local learning demos. In real projects, use `.env` files (excluded via `.gitignore` / `.dockerignore`), secret managers, and least-privilege application database users.

---

### Step 5: Inspect Live Activity With `docker logs`

```sh
# List running containers to grab the container name or ID
docker ps

# Dump all logs emitted by the container so far
docker logs mongodb

# Show only the last 20 lines (useful for noisy databases or servers)
docker logs --tail 20 mongodb

# Stream new logs in real time (press Ctrl+C to stop watching; container keeps running)
docker logs -f mongodb
```

**What to look for:** When your Node.js app opens a connection, MongoDB logs client metadata (driver name, Node.js version, connection ID) and later logs when the connection closes. If a request hangs or fails authentication, `docker logs -f` immediately shows whether the error is a bad password, wrong port, or network reachability issue.

---

## 5. How Other Stacks Follow the Exact Same Pattern

This container-network + env-var + DNS pattern is universal—you will use the exact same mental model across almost every backend stack:

### Example A: PostgreSQL + pgAdmin (Relational Stack)
```sh
docker network create pg-net

# Start PostgreSQL on the shared network
docker run -d \
  --name postgres-db \
  --network pg-net \
  -p 127.0.0.1:5432:5432 \
  -e POSTGRES_USER=dev \
  -e POSTGRES_PASSWORD=devpass \
  -e POSTGRES_DB=appdb \
  postgres:16

# Start pgAdmin (GUI) pointing to "postgres-db" by container name
docker run -d \
  --name pgadmin-ui \
  --network pg-net \
  -p 127.0.0.1:5050:80 \
  -e PGADMIN_DEFAULT_EMAIL=dev@local.test \
  -e PGADMIN_DEFAULT_PASSWORD=adminpass \
  dpage/pgadmin4
```
Inside pgAdmin, register the server with Host = `postgres-db` and Port = `5432` (not `localhost`!).

### Example B: Redis + Python/FastAPI or Node.js API (Caching Stack)
```sh
docker network create cache-net

# Internal-only Redis cache (no -p needed if only containers access it)
docker run -d \
  --name redis-cache \
  --network cache-net \
  redis:7-alpine
```
Any API container attached to `cache-net` connects to `redis://redis-cache:6379`—while your host stays completely clean and port `6379` is never exposed externally.

---

## 6. Key Takeaways & Common Pitfalls

| Pitfall | Why It Happens | How to Fix |
| :--- | :--- | :--- |
| **`mongo-express` can't reach `mongodb`** | Both containers are on different networks (or the default `bridge` without DNS). | Ensure both use `--network mongo-network`. |
| **App connects via `mongodb:27017` from the host and fails** | Your host OS does not know Docker's internal DNS names. | Use `localhost:27017` from the host; use `mongodb:27017` only from *inside* containers on `mongo-network`. |
| **Database edits disappear after `docker rm mongodb`** | Without a named volume (`-v mongo-data:/data/db`), data lives in the container's writable layer. | Mount a named volume to `/data/db` so data survives container replacement. |
| **Multi-line command fails in Bash** | Putting `# comments` between `\` continuation lines breaks shell parsing. | Strip inline comments from multi-line commands or write them in a `.sh` file cleanly. |
| **Too many manual `docker run` flags** | Repeating long commands for multi-service apps is error-prone. | Move the exact same settings (networks, ports, env vars, volumes) into a declarative `compose.yaml` file with Docker Compose. |


---

## 7. Extension Note: Docker Networking Deep Dive

### 7.1 How Packet Routing Works Under the Hood
Every container normally gets its own **network namespace** (`net`), meaning its own loopback interface (`lo`), routing table, and port space. When you attach a container to a user-defined bridge network:
1. Docker creates a **virtual Ethernet (`veth`) pair**: one end sits inside the container's `net` namespace (`eth0`), and the other plugs into the host's Linux bridge.
2. **Container-to-container traffic** on the same bridge stays inside the bridge domain and resolves via Docker's **embedded DNS** (container names and `--alias` values), with **no `-p` flag required**.
3. **Host-to-container traffic** uses port publishing (`-p`) and host NAT / firewall rules (`iptables` or `nftables` on Linux) to translate `HOST_IP:HOST_PORT` into the container's bridge IP and internal port.

```mermaid
flowchart LR
    HostClient["Host Client / Browser"] -->|127.0.0.1:8081| NAT["Host NAT / Port Publish"]
    subgraph Bridge["User-Defined Bridge (app-net)"]
        NAT --> Web["web (:80)"]
        API["api (:3000)"] <-->|Docker DNS: db| DB["db (:27017)"]
        Web -->|Docker DNS: api| API
    end
```

### 7.2 Choosing the Right Network Driver
| Driver / Mode | Scope & Isolation | DNS by Container Name | When to Use | When to Avoid |
| :--- | :--- | :--- | :--- | :--- |
| **User-defined `bridge`** | Single host, isolated `net` namespace | **Yes** | Default for multi-container apps (API, DB, admin UI, reverse proxy). | Multi-host clusters without an overlay. |
| **Default `bridge` (`docker0`)** | Single host, legacy shared bridge | **No** (no automatic name DNS) | Quick single-container checks; prefer custom bridges for apps. | Multi-service apps needing reliable names. |
| **`--internal` bridge** | Single host, no external route | **Yes** (peers only) | Databases/caches that should never initiate outbound internet calls. | Containers that must fetch packages or external APIs. |
| **`none`** | Loopback `lo` only | **No** | Offline workers, isolated sandboxes, security checks. | Any service needing DNS or peer calls. |
| **`host`** | Shares host `net` namespace | Uses host resolver | Linux workloads needing raw host ports (platform-dependent). | Portability across OSes or strict port isolation. |

### 7.3 Aliases, Multi-Network Bridges & Safe Port Binding
- **Network aliases (`--alias`):** Let a container answer to a role-specific DNS name on a network (useful during zero-downtime swaps or multi-role proxies):
  ```sh
  docker network connect --alias db-primary app-net mongo-node-1
  ```
- **Multi-homed containers:** Attach a reverse proxy or API to both `edge-net` and `data-net`, while keeping `db` strictly on `data-net` so public-facing containers don't get unnecessary lateral paths.
- **Loopback-first publishing:** Prefer `-p 127.0.0.1:27017:27017` over `-p 27017:27017` for local dev databases so LAN peers can't hit unhardened dev ports.
- **Remember `EXPOSE` != `-p`:** `EXPOSE` documents the port in image metadata; `-p` actually creates the host forwarding rule.

### 7.4 Networking Fault-Isolation Commands
```sh
# 1. Confirm both containers share the same user-defined network & inspect IPs/aliases
docker network inspect mongo-network

# 2. Check active host-to-container port mappings
docker port mongodb

# 3. Run a one-off DNS & HTTP check from inside the network
docker run --rm --network mongo-network curlimages/curl:8.12.1 -v http://mongodb:27017

# 4. Detach/reattach without recreating the container
docker network disconnect mongo-network mongo-express
docker network connect mongo-network mongo-express
```

### 7.5 Quick Diagnostic Decision Tree
- **Name fails to resolve (`Could not resolve host`):** Both containers aren't on the same user-defined network, or you're on the legacy default `bridge`. Verify with `docker network inspect <net>`.
- **Peer-to-peer works, host fails:** Missing `-p`, app is bound only to container `127.0.0.1` instead of `0.0.0.0`, or host port is already allocated. Check `docker port <name>` and `docker ps`.
- **Network won't delete (`has active endpoints`):** Stop/disconnect/remove attached containers first, then run `docker network rm <net>`.
