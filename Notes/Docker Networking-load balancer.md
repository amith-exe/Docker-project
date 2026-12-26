# Docker Networking, Load Balancing & Practice Lab

## 1. Offline / Isolated Containers (`--network none`)

By default, Docker containers can communicate over a network. Passing `--network none` disables external networking for that container completely.

### When to Use `--network none`

* **Untrusted third-party code:** Running scripts or binaries that have no reason to call the internet.
* **Code execution sandboxes:** E-learning platforms or online judges where users submit code to execute on your host.
* **Security audits / malware quarantine:** Inspecting a suspicious container safely without letting it make outbound requests.

### Example: Quarantine a Container and Verify Isolation

```sh
# 1. Start a container with no network access
docker run -d --name offline-test --network none docker/getting-started

# 2. Try pinging an external domain with a 2-second timeout (-W 2)
docker exec offline-test ping google.com -W 2
# Expected result: hangs ~2s, then fails with `ping: bad address`

# 3. Clean up when finished
docker stop offline-test && docker rm offline-test
```

---

## 2. Custom Bridge Networks & Internal DNS

A **custom bridge network** lets a specific group of containers talk to each other privately while keeping them isolated from the host and other unrelated containers.

### Why Use Custom Bridge Networks in Real Projects

* **Hide backend services:** Databases, caches, and internal app servers do **not** need `-p` published to the host machine. Only the reverse proxy / load balancer exposes a public port.
* **Automatic DNS resolution:** When containers share a custom bridge network, Docker resolves each container's `--name` to its internal IP automatically (e.g., `caddy1` and `caddy2` work like hostnames—no hardcoded IP addresses needed).

### Core Network Commands

```sh
# Create a custom bridge network named caddytest
docker network create caddytest

# List all Docker networks (verify caddytest exists)
docker network ls

# Inspect containers attached to the network and their internal IPs
docker network inspect caddytest

# Remove the network (only works after all containers leave it)
docker network rm caddytest
```

---

## 3. Load Balancing Basics (Round-Robin)

A **load balancer** sits in front of multiple backend application servers, accepts client requests, and distributes them across the backends so no single server gets overwhelmed.

* **Common strategy — Round-Robin:** Routes requests sequentially one after another:
  * Request 1 -> `caddy1`
  * Request 2 -> `caddy2`
  * Request 3 -> `caddy1`
  * Request 4 -> `caddy2`
* **Other strategies in production:** Least connections, lowest CPU/memory utilization, or IP hash.

---

## 4. Full Example: Caddy Load Balancer Over a Custom Bridge Network

### Step 1: Create Backend HTML Files

`index1.html`:

```html
<html>
  <body>
    <h1>Hello from server 1</h1>
  </body>
</html>
```

`index2.html`:

```html
<html>
  <body>
    <h1>Hello from server 2</h1>
  </body>
</html>
```

### Step 2: Create the `Caddyfile` (Load Balancer Config)

```caddyfile
localhost:80

reverse_proxy caddy1:80 caddy2:80 {
    lb_policy round_robin
}
```

* **`caddy1:80 caddy2:80`** works because all three containers share the `caddytest` bridge network, so Docker's internal DNS resolves `caddy1` and `caddy2` to their respective container IPs.
* **`lb_policy round_robin`** alternates incoming requests between the two backends.

### Step 3: Run Backend Servers (No `-p` Host Ports!) & Load Balancer

```sh
# Pull the official Caddy image (modern Go-based web server / reverse proxy)
docker pull caddy

# Create the private bridge network
docker network create caddytest

# Start backend server 1 — NO -p flag (hidden from host, only reachable on caddytest)
docker run -d --name caddy1 --network caddytest \
  -v "$PWD/index1.html:/usr/share/caddy/index.html" caddy

# Start backend server 2 — NO -p flag (hidden from host, only reachable on caddytest)
docker run -d --name caddy2 --network caddytest \
  -v "$PWD/index2.html:/usr/share/caddy/index.html" caddy

# Start the load balancer — ONLY this container publishes port 8880 to the host
docker run -d --name caddy-lb --network caddytest -p 8880:80 \
  -v "$PWD/Caddyfile:/etc/caddy/Caddyfile" caddy
```

### Step 4: Test DNS Resolution & Round-Robin Balancing

```sh
# Test internal DNS from a temporary container inside caddytest
docker run -it --rm --network caddytest docker/getting-started /bin/sh
# Inside the shell:
#   curl http://caddy1
#   curl http://caddy2
#   exit

# Test round-robin load balancing from your host (curl avoids browser caching)
curl http://localhost:8880/
curl http://localhost:8880/
curl http://localhost:8880/
```

---

## 5. When to Use What (Quick Architecture Guide)

| Flag / Pattern | When to Use It |
| :--- | :--- |
| `--network none` | Sandboxes, untrusted code execution, malware/security audits |
| `--network <custom-bridge>` (no `-p`) | Backend APIs, workers, databases (Postgres/Redis), internal microservices |
| `--network <custom-bridge>` + `-p 80:80` | Reverse proxy / load balancer (Caddy, Nginx) as the single public entry point |
| `-v "$PWD/file:/container/path"` | Bind-mounting local config files (`Caddyfile`) or static test assets during dev |

---

## 6. Commented Quick-Lookup Command Session

```sh
# Quarantine a container completely offline
docker run -d --name isolated --network none docker/getting-started
docker exec isolated ping google.com -W 2

# Create and verify a custom bridge network
docker network create caddytest
docker network ls

# Run private backend servers (named, attached to network, no host ports)
docker run -d --name caddy1 --network caddytest -v "$PWD/index1.html:/usr/share/caddy/index.html" caddy
docker run -d --name caddy2 --network caddytest -v "$PWD/index2.html:/usr/share/caddy/index.html" caddy

# Run public-facing load balancer on host port 8880 using a Caddyfile
docker run -d --name caddy-lb --network caddytest -p 8880:80 -v "$PWD/Caddyfile:/etc/caddy/Caddyfile" caddy

# Verify load balancing from host (avoids browser cache)
curl http://localhost:8880/

# Clean up containers and custom network
docker stop caddy-lb caddy1 caddy2
docker rm caddy-lb caddy1 caddy2
docker network rm caddytest
```

---

## 7. Interview-Ready Answers

### "Why would you run a container with `--network none`?"

To completely isolate a container from all external and inter-container network traffic. It is commonly used for running untrusted third-party code, building code-execution sandboxes, or quarantining compromised containers during security audits.

### "How do containers talk to each other by name without hardcoding IP addresses?"

When containers are attached to the same **user-defined (custom) bridge network**, Docker provides built-in DNS resolution. Each container's `--name` (or Compose service name) automatically resolves to its internal container IP for all other containers on that network.

### "Why shouldn't backend application servers or databases expose `-p` ports in a load-balanced setup?"

In a standard backend architecture, only the reverse proxy or load balancer should publish a port to the host/public network. Keeping backend servers and databases on an internal bridge network without `-p` shrinks the attack surface and forces all external traffic through the load balancer.

### "How does a round-robin load balancer work?"

A round-robin load balancer cycles incoming requests sequentially across a pool of healthy backend servers (Server 1 -> Server 2 -> Server 1 -> Server 2) so traffic is distributed evenly.

---

## 8. Practice Tasks (Hands-On Drills)

### Lab A: Networking & Load Balancing Drills

1. **Test offline isolation:** Run `docker run -d --name offline-test --network none docker/getting-started`, execute `docker exec offline-test ping google.com -W 2`, confirm it prints `ping: bad address`, then `docker rm -f offline-test`.
2. **Build the private network + load balancer:** Create `index1.html`, `index2.html`, and `Caddyfile`, create `caddytest`, launch `caddy1`, `caddy2` (without `-p`), and `caddy-lb` (with `-p 8880:80`).
3. **Prove load balancing & isolation:**
   * Run `curl http://localhost:8880/` 4 times in a row and confirm the output alternates between `Hello from server 1` and `Hello from server 2`.
   * Run `docker ps` and verify `caddy1` and `caddy2` have **no** host ports mapped.
4. **Clean up:** Stop and remove `caddy-lb`, `caddy1`, `caddy2`, and run `docker network rm caddytest`.

### Lab B: Containers, Ports, Exec & Volumes Micro-Tasks

* [ ] **Task 1 (Containers & Lifecycle):** Pull `nginx:alpine`. Start `web1` on `-p 8081:80` and `web2` on `-p 8082:80` (both `-d`). Verify `docker ps` shows both running with distinct host ports mapping to `80/tcp`.
* [ ] **Task 2 (Ports & Networking):** Try starting a 3rd container `web3` also on `-p 8081:80`. Verify Docker fails with `port is already allocated`. Clean up any stopped container with `docker ps -a` and `docker rm`.
* [ ] **Task 3 (Ports & Networking):** Run `web-local` with `-p 127.0.0.1:8083:80 nginx:alpine`. Verify `docker port web-local` and `docker ps` show `127.0.0.1:8083->80/tcp` instead of `0.0.0.0:8083->80/tcp`.
* [ ] **Task 4 (Exec & Debugging):** Run `docker exec web1 netstat -ltnp` (or `ss -tlnp`) to see `nginx` on port `80`. Shell in with `docker exec -it web1 /bin/sh`, overwrite `/usr/share/nginx/html/index.html` with `Hello from web1`, and `exit`. Verify `curl localhost:8081` shows `Hello from web1` while `curl localhost:8082` still shows default Nginx.
* [ ] **Task 5 (Containers & Lifecycle):** Run `docker stop web1` then `docker start web1` and verify `curl localhost:8081` keeps the change. Then run `docker stop web1 && docker rm web1` and re-run `docker run -d --name web1 -p 8081:80 nginx:alpine`. Verify `curl localhost:8081` resets to default Nginx.
* [ ] **Task 6 (Volumes & Persistence):** Create `test-vol` (`docker volume create test-vol`). Run `web-vol` with `-p 8084:80 -v test-vol:/usr/share/nginx/html nginx:alpine`. Write `Persisted!` into `/usr/share/nginx/html/index.html` via `docker exec`. Run `docker rm -f web-vol`, start a new container with `-v test-vol:/usr/share/nginx/html`, and verify `Persisted!` is still served.
* [ ] **Task 7 (Volumes & Persistence):** Remove `web-vol` and delete `test-vol` (`docker volume rm test-vol`). Re-run `docker run -d --name web-auto -p 8085:80 -v test-vol:/usr/share/nginx/html nginx:alpine` without `docker volume create`. Verify no error occurs, `docker volume ls` shows `test-vol` recreated, and `curl localhost:8085` returns default Nginx.
* [ ] **Task 8 (Containers & Lifecycle):** Stop `web1` with `docker stop web1` (`SIGTERM`) and `web2` with `docker kill web2` (`SIGKILL`). Remove all task containers (`docker rm`) and `test-vol` (`docker volume rm test-vol`). Verify `docker ps -a` and `docker volume ls` show no leftover lab resources.
