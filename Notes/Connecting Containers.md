# Docker Networking, Container-to-Container Communication & Practical Notes

## 1. Core Rule: How Containers Connect to Each Other
Containers communicate by name automatically when they share a **user-defined bridge network** (`docker network create <name>`). Docker's embedded DNS resolves each container's `--name` (and any `--alias`) to its current IP inside that network.

- **Container -> Container:** Use `<container-name>:<container-port>` (for example, `http://web-app:80` or `db-svc:5432`). No `-p` required.
- **Host / Browser -> Container:** Use `localhost:<host-port>` or `127.0.0.1:<host-port>`. Requires `-p`.
- **Avoid the legacy default `bridge`:** Default `bridge` (`docker0`) does not provide the same automatic name-based DNS behavior for multi-service apps.
- **App bind address:** The service inside the target container must listen on `0.0.0.0` (or the container interface), not container-local `127.0.0.1`.

```mermaid
flowchart LR
    Host["Host / Browser"] -->|127.0.0.1:8080 -> :80| Edge["edge-proxy (published)"]
    subgraph Net["app-net (user-defined bridge)"]
        Edge -->|Docker DNS: web-app:80| Web["web-app (:80, no -p)"]
        Web -->|Docker DNS: db-svc:5432| DB["db-svc (:5432, no -p)"]
    end
```

---

## 2. How Packet Resolution & Routing Work Under the Hood
1. **Network attachment:** Joining `app-net` places each container's virtual Ethernet (`veth`) peer on the same Layer-2 bridge segment with its own isolated `net` namespace (`eth0`, `lo`, routes).
2. **Embedded DNS lookup:** Container DNS queries hit Docker's internal resolver (commonly `127.0.0.11` in `/etc/resolv.conf`), returning the target container's current bridge IP.
3. **Direct bridge traffic:** Requests stay inside the bridge without traversing host port forwarding.
4. **IP churn resilience:** Recreating a container can change its IP, while DNS updates the name record—so always keep names/aliases in connection strings instead of hard-coded IPs.

---

## 3. Simple Example: Connecting Two Containers

```sh
# 1. Create a user-defined bridge network (enables automatic container-name DNS)
docker network create app-net

# 2. Start the server container with a stable name and NO -p flag (internal only)
docker run -d --name web-app --network app-net nginx:alpine

# 3. Run a temporary client on the same network and call "web-app" by name
#    --rm deletes the client container automatically after the command exits
docker run --rm --network app-net curlimages/curl:8.12.1 -sS http://web-app/ | head -n 3
```

---

## 4. Network Aliases & Multi-Network Bridging

```sh
# Attach an existing running container to app-net under an extra DNS alias
docker network connect --alias backend app-net web-app

# Resolve via the alias instead of the original container name
docker run --rm --network app-net curlimages/curl:8.12.1 -sS http://backend/ | head -n 1

# Detach when no longer needed
docker network disconnect app-net web-app
```

- **Aliases** are useful for role names (`db-primary`, `auth-api`) or swapping backends without changing client config.
- **Multi-network membership** lets a proxy or API bridge two networks while keeping databases on a separate internal segment.

---

## 5. Verifying Isolation Between Networks

```sh
# Create a second network
docker network create other-net

# Confirm a container outside app-net cannot reach web-app by name
docker run --rm --network other-net curlimages/curl:8.12.1 --max-time 2 http://web-app/
```

---

## 6. Inspect, Debug & Clean Up

```sh
# Inspect attached containers, aliases, subnets, and assigned IPs
docker network inspect app-net

# Confirm web-app has no published host ports
docker ps --format 'table {{.Names}}\t{{.Ports}}'

# Check the resolver inside a running container
docker exec web-app cat /etc/resolv.conf

# Clean up container and both networks
docker rm -f web-app
docker network rm app-net other-net
```

---

## 7. Quick Troubleshooting Checklist
- **Name resolution fails (`Could not resolve host`):** Both containers are not on `app-net`, or `--name` / `--alias` does not match. Check `docker network inspect app-net`.
- **Works inside network, fails from host:** Missing `-p`, app bound only to `127.0.0.1` inside the container, or host port conflict. Check `docker port <name>`.
- **`docker network rm` rejected:** Stop, disconnect, or remove attached containers first.
