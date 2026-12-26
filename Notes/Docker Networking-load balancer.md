# Docker Networking, Load Balancing & Practice Lab

This guide explains how containers connect to one another, how published ports expose services, and how to build a small Caddy load balancer. Examples use Docker Engine with a shell such as Bash. Run commands from a directory where you can create the example files.

> **Safety note:** A container without a published port is not automatically unreachable from every host or network path. Network isolation depends on the network driver, host configuration, firewall, and Docker platform. Publish only the ports you intend to expose, and bind to `127.0.0.1` for host-local testing.

## 1. How Docker networking works

A container has its own network namespace: its own interfaces, routes, and ports. Docker connects that namespace to one or more Docker networks. Containers on the same user-defined bridge can normally communicate using container ports and Docker's embedded DNS; they do not need host port publishing to communicate with one another.

A container listening on port `80` is not the same as a host port `8080`. `-p 8080:80` forwards traffic from host port `8080` to container port `80`. The application inside the container must listen on an address reachable through its container interface (usually `0.0.0.0`, not only `127.0.0.1`).

### Common network drivers

| Driver / mode | What it does | Use it when | Avoid it when |
| :--- | :--- | :--- | :--- |
| `bridge` | Connects containers on one Docker host. User-defined bridges provide container-name DNS and network-level isolation. | Local development and single-host apps with separate service networks. | You need multi-host connectivity; use an overlay-capable setup instead. |
| `host` | Shares the host network namespace; container ports use the host directly. | A Linux workload needs host networking and you understand the reduced isolation. | You need port mapping, network isolation, or portable behavior. Host mode behaves differently on Docker Desktop. |
| `none` | Disables external networking for the container (loopback remains). | Offline batch jobs or workloads that truly need no network access. | The workload must download dependencies, resolve DNS, or talk to another service. |
| `overlay` | Connects services across Docker hosts in a Swarm. | Swarm services need multi-host communication. | A single-host project; a bridge is simpler. |
| `macvlan` | Gives containers addresses on a physical LAN. | A legacy/LAN integration specifically requires containers to appear as LAN devices. | Ordinary app-to-app communication; it adds LAN and host-connectivity complexity. |

Docker Compose typically creates a user-defined bridge for a project. Services can reach one another by service name, for example `http://api:8080`, without publishing the API port to the host.

## 2. Bridge networks, DNS, and isolation

A user-defined bridge is usually the right choice for a single-host application. Put only related services on the same network. Docker provides DNS for container names and network aliases on user-defined networks; avoid hard-coding container IP addresses because they can change when a container is recreated. The legacy default `bridge` does not provide the same automatic name-based DNS behavior.

Create and inspect a network:

```sh
docker network create app-net
docker network ls
docker network inspect app-net
```

Start two example services on that network. The first is not published to a host port; it is reachable by peers on `app-net` at `web:80`.

```sh
docker run -d --name web --network app-net nginx:alpine
docker run --rm --network app-net curlimages/curl:8.12.1 http://web/
```

The second command runs a temporary curl container, makes a request using Docker DNS, then removes that temporary container. The host can reach the service through a published port if configured, but containers on the same bridge do not need one for their internal traffic.

To attach an existing container, use `docker network connect app-net container-name`; to detach it, use `docker network disconnect app-net container-name`. A container may be attached to more than one network when it needs to bridge distinct service groups. Avoid attaching a public-facing proxy to networks it does not need.

### Internal-only network

Use `--internal` when containers on a network should communicate with one another but the network should not provide normal external connectivity. This is not a replacement for host firewall policy or application authentication.

```sh
docker network create --internal data-net
docker run -d --name db --network data-net postgres:16
```

Do not use this minimal database example as a production deployment: configure credentials, durable storage, health checks, and appropriate database settings before relying on it.

## 3. Offline containers (`--network none`)

`none` gives the container loopback but no external network interface. It is suitable for tasks that do not need network access. It does not by itself protect the host from unsafe code; containers still share the host kernel, so use appropriate isolation and resource limits for untrusted workloads.

```sh
docker run --rm --network none alpine:3.21 sh -c 'ip addr; wget -T 2 -qO- https://example.com || echo "No external connection"'
```

The test command's exact error varies by image and DNS configuration. The important check is that an external connection cannot be established. Do not rely on `ping` being installed or on a particular DNS error message.

## 4. Publishing ports safely

| Example | Meaning | Use it when | Avoid it when |
| :--- | :--- | :--- | :--- |
| `-p 8080:80` | Publish container TCP port 80 on host port 8080, normally on all host interfaces. | A service needs to accept traffic arriving at the host. | The service should only be reachable by peer containers or host-local clients. |
| `-p 127.0.0.1:8080:80` | Publish only on host loopback. | Local development, admin tools, or tests that should not be reachable from other machines. | Remote users or another machine must connect. |
| `-p 127.0.0.1:8080:80/udp` | Publish UDP container port 80 on host loopback port 8080. | The application uses UDP and should be host-local. | The application uses TCP; protocol matters. |
| `-P` | Publish ports marked `EXPOSE` in the image on dynamically assigned host ports. | Quick experiments when the exact host port does not matter. | Stable URLs, firewall rules, or scripts require a known host port. |

`EXPOSE` in an image is documentation/metadata; it does not publish a port by itself. Use `docker port container-name` to see active mappings. On Linux, firewall and routing rules still matter; on Docker Desktop, networking passes through the Desktop VM and may differ from native Linux.

## 5. Load balancing with Caddy

A load balancer accepts requests at one entry point and forwards them to backend servers. In this example, only Caddy publishes a host port. The two backend containers share a private user-defined bridge with Caddy and are addressed by their names.

### Step 1: Create the two backend pages

```sh
printf '<h1>Hello from server 1</h1>\n' > index1.html
printf '<h1>Hello from server 2</h1>\n' > index2.html
```

### Step 2: Create the Caddy configuration

Save as `Caddyfile` in the same directory:

```caddyfile
:80 {
    reverse_proxy caddy1:80 caddy2:80 {
        lb_policy round_robin
    }
}
```

`:80` makes Caddy listen on port 80 inside its container. Docker's embedded DNS resolves `caddy1` and `caddy2` because all three containers join `caddytest`. Round-robin chooses backends cyclically for requests; do not assume every pair of separate browser requests will visibly alternate, since connections, concurrent traffic, and retries can affect observations.

### Step 3: Start the network, backends, and load balancer

Run from the directory containing all three files. The `:ro` suffix makes the mounted files read-only inside the containers.

```sh
docker network create caddytest

docker run -d --name caddy1 --network caddytest \
  -v "$PWD/index1.html:/usr/share/caddy/index.html:ro" caddy:2

docker run -d --name caddy2 --network caddytest \
  -v "$PWD/index2.html:/usr/share/caddy/index.html:ro" caddy:2

docker run -d --name caddy-lb --network caddytest \
  -p 127.0.0.1:8880:80 \
  -v "$PWD/Caddyfile:/etc/caddy/Caddyfile:ro" caddy:2
```

Backends have no host port mapping. This keeps them off the host's published-port entry point, but is not a substitute for host firewall rules or application-level security. The load balancer is bound to host loopback for a safe local lab; change `127.0.0.1` only if you intentionally need remote access and have secured the host.

### Step 4: Test name resolution and requests

```sh
# Query each backend directly from a temporary container on the same network
docker run --rm --network caddytest curlimages/curl:8.12.1 -sS http://caddy1/
docker run --rm --network caddytest curlimages/curl:8.12.1 -sS http://caddy2/

# Send repeated requests through Caddy from the host
for i in 1 2 3 4; do curl --fail --silent --show-error http://127.0.0.1:8880/; done

# Confirm which ports, if any, are published
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

You should see responses from both backend pages over repeated requests. The exact order can vary. `caddy1` and `caddy2` should have no host port mapping; `caddy-lb` should show `127.0.0.1:8880->80/tcp`.

## 6. Docker networking command and flag reference

Flags below are the ones used in this guide; Docker has additional options. Run `docker COMMAND --help` for the installed version's complete reference.

| Command / flag | What it does | Use it when | Avoid it when |
| :--- | :--- | :--- | :--- |
| `docker network create NAME` | Creates a network (bridge by default on a single host). | You want a named network with container-name DNS and clear service grouping. | A project already has a suitable Compose-managed network. |
| `docker network create --driver bridge NAME` | Explicitly chooses the bridge driver. | You want the command to document the intended single-host driver. | You need cross-host service networking; use an overlay/Swarm design. |
| `docker network create --internal NAME` | Creates a network without normal external connectivity. | Services need private peer communication only. | Members need internet access or external DNS/services. |
| `docker network create --subnet CIDR --gateway IP NAME` | Sets an explicit address range and gateway. | Network planning or a route conflict requires a chosen range. | Default automatic address allocation is sufficient; avoid overlaps with LAN/VPN routes. |
| `docker network ls` | Lists networks. | Checking network names and drivers. | You need detailed membership or IP information; use `inspect`. |
| `docker network inspect NAME` | Shows network settings and attached containers. | Debugging membership, subnet, gateway, and assigned IPs. | You only need a quick list. |
| `docker network connect [--alias NAME] NETWORK CONTAINER` | Attaches a running container; optional alias gives it another DNS name on that network. | Adding an existing service to a network or giving it a network-specific name. | The container should not have access to that service group. |
| `docker network disconnect NETWORK CONTAINER` | Detaches a container from a network. | Removing an unnecessary network path. | The container depends on the network to serve its workload. |
| `docker network rm NAME` | Removes an unused network. | Cleaning up a lab after containers are removed/disconnected. | Containers are still attached; Docker will reject removal. |
| `docker run --network NAME` | Starts a container attached to a chosen network. | Services need private communication and DNS by name. | The service should be isolated (`none`) or use another specific networking mode. |
| `docker run --network none` | Starts the container without external networking. | A task genuinely requires no network. | The task needs package downloads, DNS, or service calls. |
| `docker run --network host` | Uses the host network namespace. | A workload specifically needs host networking and platform behavior is understood. | You expect `-p` mappings or network-namespace isolation. |
| `docker run --name NAME` | Assigns a stable human-readable container name. | Referencing a container in network commands, logs, or cleanup. | The name is already in use; Docker container names must be unique. |
| `docker run -d` | Runs the container in the background. | Long-running servers such as Nginx or Caddy. | Interactive troubleshooting where you want attached logs; omit `-d`. |
| `docker run --rm` | Removes the container after it exits. | One-off clients and temporary test containers. | A service container needs to be stopped/restarted or inspected later. |
| `docker run -p HOST:CONTAINER` | Publishes a TCP port; bare host IP generally means all host interfaces. | A client outside that Docker network must reach the service. | Peer containers alone need access, or exposure is unintended. |
| `docker run -p 127.0.0.1:HOST:CONTAINER` | Publishes only on host loopback. | Host-local development and test endpoints. | Clients on other machines must connect. |
| `docker run -P` | Publishes image-declared exposed ports on dynamically selected host ports. | Quick manual tests with no fixed port requirement. | A stable port is required. |
| `docker run -v HOST_PATH:CONTAINER_PATH:ro` | Bind-mounts a host file/directory read-only into a container. | Supplying local config or static files without allowing container writes. | You need portable named storage, or the host path is not trusted/available. |
| `docker port CONTAINER` | Prints published port mappings. | Verifying the host-to-container mapping. | You want to inspect internal network membership; use `network inspect`. |
| `docker exec -it CONTAINER COMMAND` | Starts an interactive command in a running container (`-i` keeps stdin open; `-t` allocates a terminal). | Opening a shell for interactive debugging. | Running unattended scripts; use non-interactive `docker exec CONTAINER COMMAND`. |
| `docker logs CONTAINER` | Prints container stdout/stderr. | Checking application startup errors and request logs. | The app writes logs only to files; inspect its logging configuration. |
| `docker stop CONTAINER` | Gracefully asks the container's main process to stop, then eventually force-stops after the timeout. | Normal shutdown and cleanup. | Immediate termination is required; `docker kill` is more abrupt. |
| `docker rm CONTAINER` | Removes a stopped container. | Cleaning up after stopping a container. | It is running; stop it first, or use `docker rm -f` only when force removal is intentional. |

## 7. Troubleshooting checklist

| Symptom | Check |
| :--- | :--- |
| A container cannot resolve another container name | Confirm both are attached to the same user-defined network with `docker network inspect NAME`; check the target container name/alias. Name-based discovery is not equivalent on the legacy default bridge. |
| Host request fails but container-to-container request works | Check `docker port NAME`, whether the app listens on the container interface and correct port, and whether the host port is already in use. |
| Container starts but service is unreachable | Check `docker logs NAME`, the app's listening address/port, network membership, and published-port configuration. |
| Port appears exposed unexpectedly | Inspect `docker ps` and `docker port`; remove an unintended `-p`/`-P` mapping and recreate the container. |
| Network removal fails | Inspect attached containers, then disconnect or remove only the lab containers that should leave that network. |

## 8. Cleanup for the Caddy lab

```sh
docker stop caddy-lb caddy1 caddy2
docker rm caddy-lb caddy1 caddy2
docker network rm caddytest
```

For a quick lab reset only, `docker rm -f caddy-lb caddy1 caddy2` force-stops and removes those named containers. Check names before using it; it does not remove the network or local files.

## 9. Practice tasks

1. Create a user-defined bridge and start two containers on it. From a temporary curl container, request each backend by container name.
2. Start a web server with `-p 127.0.0.1:8081:80`. Confirm it responds on the host and inspect its mapping with `docker port`.
3. Start another service without `-p` and confirm a peer on the same network can reach it while no host port mapping appears in `docker ps`.
4. Run a temporary Alpine container with `--network none`. Inspect interfaces and verify it cannot reach an external address. Do not depend on a particular `ping`/DNS error string.
5. Complete the Caddy lab. Send multiple requests and identify both backend responses; do not treat strict alternation as a guaranteed outcome for every test setup.
6. Stop and remove the lab containers, then remove the network. Verify the lab resources are gone with `docker ps -a` and `docker network ls`.

## 10. Interview-ready answers

**How do containers communicate by name?** Containers on the same user-defined network can use Docker's embedded DNS to resolve container names or network aliases to the current container address.

**What is the difference between `EXPOSE` and `-p`?** `EXPOSE` documents a container port in image metadata; `-p` creates a host-to-container port mapping.

**Why keep backend ports unpublished?** Peer containers on the same network can use container ports directly. Not publishing a backend port avoids adding a host port entry point, while the proxy publishes the intended entry point. This reduces exposure but does not replace firewall rules or authentication.

**What does `--network none` mean?** The container has no external network connectivity (loopback remains). Use it only when the workload does not need any network service.
