# Docker Compose Complete Notes: YAML Syntax, Commands, Templates & Practice

---

## 1. What Docker Compose Is & Why It Exists
**Docker Compose** is a tool for defining, configuring, and running multi-container applications using a declarative YAML file (traditionally `docker-compose.yml` or modern `compose.yaml`).

Instead of manually running:
1. `docker network create ...`
2. A long `docker run` for your database (`-d`, `-p`, `-e`, `--name`, `--network`)
3. Another long `docker run` for your admin UI or backend (`-d`, `-p`, `-e`, `--name`, `--network`)
4. Manual `docker stop` / `docker rm` / `docker network rm` loops

Compose maps every container's runtime flags into structured YAML inside your repository so 2 or 10+ containers can be started, inspected, updated, and torn down together.

```mermaid
flowchart LR
    File["compose.yaml / docker-compose.yml"] --> Engine["Docker Compose CLI"]
    Engine --> Net["Auto User-Defined Bridge Net\n(<project>_default)"]
    Engine --> S1["Service: mongodb (:27017)"]
    Engine --> S2["Service: mongo-express (:8081)"]
    Engine --> S3["Service: redis-cache (:6379)"]
    S2 -->|DNS: mongodb| S1
    S3 -->|DNS: mongodb| S1
```

---

## 2. `docker run` vs. Docker Compose Mapping

| Concept | Imperative `docker run` | Declarative Compose YAML |
| :--- | :--- | :--- |
| Service definition | Repeated `docker run` commands | Entries under `services:` |
| Container / DNS name | `--name mongodb` | Service key `mongodb:` (plus optional `container_name:`) |
| Image & version tag | `mongo:latest` / `mongo:7` | `image: mongo:7` |
| Port forwarding | `-p 8080:8081` | `ports: ["8080:8081"]` |
| Environment variables | `-e KEY=VALUE` | `environment:` map/list or `env_file:` |
| Network & DNS | `docker network create` + `--network` | Automatic `<project>_default` bridge network |
| Data persistence | `docker volume create` + `-v vol:/path` | `volumes:` mount + top-level `volumes:` |

---

## 3. YAML Syntax Rules You Must Know
YAML is **indentation-sensitive** and strict about formatting:
- **Spaces only, never tabs:** Use consistent 2-space indentation.
- **Mappings (`key: value`):** Colon followed by a space defines object keys.
- **Sequences / lists (`- item`):** Used for `ports`, `volumes`, `depends_on`, `secrets`, etc.
- **Strings with colons or ports:** Quote port mappings like `"127.0.0.1:8080:8081"` so YAML doesn't misparse them.
- **Comments (`#`):** Ignored by parsers; great for documenting why a port or env var exists.
- **Anchors / overrides:** Keep secrets out of committed YAML by referencing `.env` or `env_file`.

---

## 4. Video Walkthrough Example (MongoDB + Mongo Express + Added Cache Container)

This expands the MongoDB and Mongo Express demo with an added **Redis** container (`redis-cache`) to practice adding a third service to an existing stack.

```yaml
# Optional legacy header (omit in modern Compose v2; kept here only for reference if reading older files)
# version: "3"

services:
  # Database service — DNS hostname inside the Compose network is "mongodb"
  mongodb:
    image: mongo:latest
    # Publish host 27017 -> container 27017 (bind to 127.0.0.1 for local-only safety)
    ports:
      - "127.0.0.1:27017:27017"
    # Startup environment variables (maps to -e on docker run)
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    # Named volume for data persistence across container recreation
    volumes:
      - mongo-data:/data/db
    restart: unless-stopped

  # Web UI for inspecting MongoDB collections and documents
  mongo-express:
    image: mongo-express:latest
    # Example of host port (8080) forwarding to container port (8081)
    ports:
      - "127.0.0.1:8080:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: password
      # Connects by service name over Compose's automatic network
      ME_CONFIG_MONGODB_SERVER: mongodb
    depends_on:
      - mongodb
    restart: unless-stopped

  # Added container: in-memory cache/session store (internal only, no host port needed)
  redis-cache:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis-data:/data
    restart: unless-stopped

# Top-level named volumes so data survives container restarts/recreation
volumes:
  mongo-data:
  redis-data:
```

### Important Behavior Notes
- **Automatic network creation & removal:** On `up`, Compose creates `<project>_default` (e.g., `my-app_default`) so services reach each other by name. On `down`, Compose stops/removes containers **and** removes that default network (recreated on the next `up`).
- **Startup order vs. readiness:** `depends_on` orders container starts, not database readiness—apps may retry briefly while `mongodb` initializes.
- **Ephemeral vs. persistent data:** Without `volumes:`, recreating a container wipes changes made inside its writable layer.

---

## 5. General Reusable Compose File Template

```yaml
name: app-stack

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    image: local/app-api:dev
    env_file:
      - .env
    environment:
      APP_ENV: development
      DB_HOST: db
      DB_PORT: "5432"
      REDIS_HOST: redis
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - ./app:/app:ro
    networks:
      - frontend-net
      - backend-net
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8000/health || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    env_file:
      - .env
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-postgres}"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    networks:
      - backend-net
    restart: unless-stopped

networks:
  frontend-net:
    driver: bridge
  backend-net:
    driver: bridge
    internal: true

volumes:
  pg-data:
  redis-data:
```

---

## 6. Complete Docker Compose CLI Commands Reference

### Legacy vs. Modern CLI
- **Modern (recommended):** `docker compose <subcommand>` (Compose v2 plugin).
- **Legacy (older scripts/docs):** `docker-compose <subcommand>` (standalone v1 binary).

### Core Lifecycle & Inspection Commands

| Command | What It Does | When to Use |
| :--- | :--- | :--- |
| `docker compose up -d` | Creates network/volumes (if needed) and starts services in background | Starting or updating the stack |
| `docker compose -f compose.yaml up -d` | Explicitly targets a specific Compose file | Custom filename or multiple environments |
| `docker compose up -d --build` | Rebuilds images from `build:` before starting | After changing a `Dockerfile` or app code |
| `docker compose down` | Stops & removes containers and default network (keeps volumes) | Normal shutdown / cleanup |
| `docker compose down -v` | Stops & removes containers, network, **and named volumes** | Full database reset (destructive) |
| `docker compose down --rmi all` | Also removes images used by services | Deep local disk cleanup |
| `docker compose ps` | Lists project containers, status, and port mappings | Quick health check |
| `docker compose config` | Validates and prints merged/interpolated YAML | Debugging env substitution or syntax |
| `docker compose logs -f [service]` | Streams stdout/stderr (all services or one) | Troubleshooting startup/connection errors |
| `docker compose exec <svc> <cmd>` | Runs an interactive command inside a running service | Shelling in (`sh`/`bash`) or DB checks |
| `docker compose run --rm <svc> <cmd>` | Runs a one-off container from service config and removes it | Migrations, tests, one-shot scripts |
| `docker compose pull` | Downloads newer images for services | Updating base images |
| `docker compose stop` / `start` / `restart` | Stops, starts, or restarts without removing containers | Temporary pause or quick reload |
| `docker compose build --no-cache` | Rebuilds service images ignoring layer cache | Fixing stale build caches |

---

## 7. Quick Practice & Verification Workflow

1. Save the MongoDB + Mongo Express + Redis YAML as `compose.yaml`.
2. Run `docker compose config` to confirm valid YAML and resolved values.
3. Run `docker compose up -d`, then verify containers with `docker compose ps` and the network with `docker network ls`.
4. Stream logs with `docker compose logs -f mongo-express` until connected, then open `http://127.0.0.1:8080`.
5. Test normal teardown with `docker compose down`, then `docker compose up -d` again to confirm the network is recreated and named volumes retain data.
---

## 8. Extension Note: YAML Syntax in Detail (Mapped to Dictionaries & Arrays)

YAML is just a clean, indentation-based way to write **nested dictionaries (key-value maps)** and **arrays (ordered lists)**—the exact same data structures you already use in Python (`dict` / `list`), JavaScript (`object` / `array`), or JSON.

### 8.1 Side-by-Side Mental Model: YAML vs. Dictionary/Array (JSON / Python)

| Concept | YAML Syntax | Equivalent JSON / JS Object / Python `dict` |
| :--- | :--- | :--- |
| **Dictionary (Mapping)** | `key: value` (colon + space) | `{"key": "value"}` |
| **Array (Sequence)** | `- item` (dash + space) | `["item"]` |
| **Nested Dictionary** | Indent 2 spaces under parent key | `{"parent": {"child": "val"}}` |
| **Array of Dictionaries** | `-` followed by indented `key: val` | `[{"name": "a"}, {"name": "b"}]` |
| **Inline Array (Flow Style)** | `["a", "b"]` | `["a", "b"]` |
| **Inline Dictionary (Flow Style)** | `{k1: v1, k2: v2}` | `{"k1": "v1", "k2": "v2"}` |
| **Comment** | `# ignored by parser` | *(Not supported in JSON)* |

### 8.2 Breaking Down Every YAML Structure Using Docker Compose

#### A. Nested Dictionaries (`services` -> `mongodb` -> `environment`)
Every time a key has no value on the same line and the next line is indented by 2 spaces, you are opening a **nested dictionary**.

**YAML:**
```yaml
services:
  mongodb:
    image: mongo:7
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
```

**What it actually parses into (Dictionary inside Dictionary):**
```json
{
  "services": {
    "mongodb": {
      "image": "mongo:7",
      "environment": {
        "MONGO_INITDB_ROOT_USERNAME": "admin",
        "MONGO_INITDB_ROOT_PASSWORD": "password"
      }
    }
  }
}
```

#### B. Arrays / Lists (`ports`, `volumes`, `depends_on`, `command`)
Every line starting with `- ` (hyphen **plus a space**) adds an element to an **array**.

**YAML:**
```yaml
services:
  api:
    ports:
      - "127.0.0.1:8000:8000"
      - "127.0.0.1:8443:8443"
    depends_on:
      - mongodb
      - redis
    command: ["node", "server.js", "--port", "8000"]
```

**What it actually parses into (Arrays inside a Dictionary):**
```json
{
  "services": {
    "api": {
      "ports": [
        "127.0.0.1:8000:8000",
        "127.0.0.1:8443:8443"
      ],
      "depends_on": ["mongodb", "redis"],
      "command": ["node", "server.js", "--port", "8000"]
    }
  }
}
```

#### C. `environment` as a Dictionary vs. an Array
Docker Compose accepts `environment` in **either** format—both produce the same key-value pairs inside the container:

```yaml
# Dictionary style (most readable)
environment:
  DB_HOST: mongodb
  DB_PORT: "27017"

# Array of "KEY=VALUE" strings style (matches `docker run -e`)
environment:
  - DB_HOST=mongodb
  - DB_PORT=27017
```

#### D. Array of Dictionaries (Used in `configs`, `secrets`, `ports` long syntax)
When you see `- ` followed by `key: value`, you are creating a **list of objects**:

**YAML:**
```yaml
ports:
  - target: 80
    published: 8080
    protocol: tcp
  - target: 443
    published: 8443
    protocol: tcp
```

**Equivalent JSON:**
```json
{
  "ports": [
    { "target": 80, "published": 8080, "protocol": "tcp" },
    { "target": 443, "published": 8443, "protocol": "tcp" }
  ]
}
```

### 8.3 Common YAML Gotchas That Break `compose.yaml`
1. **Tabs instead of spaces:** YAML rejects tab indentation. Always use **2 spaces**.
2. **Missing space after `:` or `-`:**
   - Wrong: `image:mongo` or `-mongodb` (parsed as one plain string)
   - Right: `image: mongo` and `- mongodb`
3. **Unquoted numbers, booleans, and colons:**
   - YAML auto-types `yes`/`no`/`on`/`off`/`true`/`false` as booleans and `27017` as an integer.
   - Always quote port mappings (`"8080:8081"`, `"127.0.0.1:27017:27017"`) and string env values (`"27017"`, `"true"`) so YAML doesn't coerce them unexpectedly.
4. **Empty value means `null` (or empty dictionary):**
   ```yaml
   volumes:
     mongo-data:   # Top-level key with empty/null value tells Compose to create a default named volume
   ```
5. **Validate before running:** Run `docker compose config` to verify your indentation and see the exact parsed structure before starting containers.
