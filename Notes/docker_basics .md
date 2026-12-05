# Docker Basics: Core Concepts & Interview Notes

## 1. Core Definitions
* **Docker:** A platform for building, shipping, and running applications inside isolated environments called containers across desktop, servers, and cloud environments.
* **Container:** A standard, lightweight unit of software that packages application code and its runtime dependencies so it behaves consistently across environments. Each container is an isolated instance (like an object) created from an image, with its own read-write layer.
* **Image:** A read-only template (definition) containing the code, runtime, environment, filesystem, and startup setup needed to create containers. Think of an **image** like a class and a **container** like a running instance of that class. Named in `namespace/name:tag` format (for example, `docker/getting-started:latest` or `ghost`), where `:tag` specifies the version (defaulting to `latest`).
* **Volume:** Persistent storage managed outside a container's writable layer so data survives container restarts, recreation, or deletion.

## 2. Containers vs. Virtual Machines (VMs)
* **Virtual Machines** virtualize hardware (emulating low-level hardware), usually requiring a full guest OS and taking longer to boot.
* **Containers** virtualize at the **operating system level**, sharing the host OS kernel while isolating processes and resources using Linux **namespaces** and kernel isolation features.
* **Practical impact:** Containers boot in seconds, use far less overhead than full VMs, and let you run multiple isolated container instances on a single host.

## 3. Images, Ephemeral State & Persistence
* **Pulling vs. building images:**
  * `docker pull <image>[:tag]` downloads an existing image from a registry (such as Docker Hub).
  * `docker build` builds a new image from a `Dockerfile`.
* **Container writable layer vs. volume:**
  * A container has a read-write filesystem layer, but **deleting a container and starting a new one from the same image** starts fresh from the image and loses unpersisted changes inside that container.
  * **Restarting a stopped container** preserves changes in its writable layer.
  * **Volumes (`-v vol_name:/path/in/container`)** store persistent state outside any single container—such as Ghost's `/var/lib/ghost/content` directory and SQLite database (`ghost-dev.db`)—so data survives when you stop/remove a container and start a new one.
* **Auto-creation of missing named volumes:** If you delete `ghost-vol` (`docker volume rm ghost-vol`) and then run `docker run ... -v ghost-vol:/var/lib/ghost/content ghost`, Docker does **not** error—it automatically creates a new empty `ghost-vol` volume, giving you a fresh site without the old posts.

## 4. Running Commands Inside Containers (`docker exec`)
* Instead of SSHing into a VM, you can run commands inside an **already running** container using `docker exec <CONTAINER_ID> <command>` (for example, `ls` or `touch hacker.log`).
* **Inspecting listening ports:** Running `docker exec <CONTAINER_ID> netstat -ltnp` shows which program/process is bound to port `80` serving the web page (such as `nginx` in the getting-started container).
* **Interactive shell (`-it` + `/bin/sh`):**
  * `-i` keeps standard input open (interactive).
  * `-t` allocates a pseudo-TTY terminal.
  * `docker exec -it <CONTAINER_ID> /bin/sh` opens a shell inside the container so you can navigate directories (such as `/usr/share/nginx/html` and `/tutorial`), inspect or edit files (like overwriting `index.html`), and leave with `exit`.

## 5. Examples from This Study Set
* **Static web tutorial (`docker/getting-started`):** Runs detached (`-d`), maps host port `8965` to container port `80` (`-p 8965:80`), and serves web pages over HTTP.
* **Multiple instances:** Running five `docker/getting-started` containers on distinct host ports (`8965` through `8969`) while each maps to internal container port `80` (since two processes on the same OS host cannot bind the same host port).
* **Stateful CMS (`ghost`):** Uses `-e` environment variables (`NODE_ENV=development`, `url=http://localhost:3001`, `database__connection__filename=/var/lib/ghost/content/data/ghost-dev.db`), maps `3001:2368`, and mounts `-v ghost-vol:/var/lib/ghost/content` to persist posts across container recreation.

## 6. Interview-Ready Answers

### "What is Docker, and how is it different from a Virtual Machine?"
Docker packages an application and its dependencies into a portable container so it runs predictably across environments. Unlike a VM—which virtualizes hardware and typically runs a full guest OS—Docker containers share the host OS kernel and isolate environments at the OS level, giving faster startup times and lower resource overhead.

### "What is the difference between a Docker image and a container?"
An **image** is a read-only template or blueprint containing the code, runtime, dependencies, and startup configuration. A **container** is a live (or stopped) instance created from that image with its own isolated process space and writable layer—similar to a class versus an object.

### "Why do we need Docker volumes, and what happens when you recreate a container?"
A container's writable layer is tied to that container's lifecycle: deleting the container and starting a new one from the image resets back to the image and drops changes made inside the old container. Volumes store persistent data outside the container so state (databases, media, CMS content) survives container replacement.

### "What do `docker exec -it ... /bin/sh`, `docker stop`, and `docker kill` do?"
`docker exec -it <id> /bin/sh` opens an interactive terminal session inside a running container for debugging or inspecting files. `docker stop` sends `SIGTERM` for a graceful shutdown, whereas `docker kill` sends `SIGKILL` to force-stop a container immediately.

## 7. Quick Follow-Up Traps to Watch For
* **Port order:** `-p 8965:80` is `HOST_PORT:CONTAINER_PORT`—your browser hits `localhost:8965`, while the container listens on `80`.
* **Restart vs. recreate:** Restarting a stopped container keeps its writable-layer changes; removing and recreating from the image does not.
* **Missing volume name on `docker run`:** Passing `-v ghost-vol:/path` creates `ghost-vol` automatically if it doesn't exist yet.


# Docker Ports: How They Work & Quick Reference

## 1. What a Port Is in Docker
A **port** is a numbered network endpoint (`0` to `65535`) used by processes to send and receive network traffic.

Inside Docker, there are two separate port namespaces:
* **Container port:** The port your application listens on **inside** its own isolated network namespace (for example, `80` for Nginx or `2368` for Ghost).
* **Host port:** The port on **your machine** (or VM) where external traffic from your browser, other local apps, or the outside network arrives.

By default, containers are isolated—publishing a port explicitly maps a host port to a container port so traffic can cross from the host into the container.

## 2. How Port Publishing Works (`-p` / `--publish`)
Use `-p <host_port>:<container_port>` with `docker run` to forward traffic from the host to the container:

```sh
docker run -d -p 8965:80 docker/getting-started:latest

## 5. Important Edge Cases & Production Details

### 1. Localhost-Only Binding (`127.0.0.1` vs `0.0.0.0`)
* `-p 8965:80` binds to `0.0.0.0:8965` by default, exposing the port on **all** host network interfaces (LAN/public IP if unfirewalled).
* `-p 127.0.0.1:8965:80` restricts access to **your local machine only**—essential for local admin tools or databases you don't want exposed on Wi-Fi/LAN.

### 2. The Container `127.0.0.1` Bind Trap
* Your application inside the container **must listen on `0.0.0.0`** (all interfaces inside the container), not `127.0.0.1`.
* Because each container has its own loopback (`127.0.0.1`), an app bound only to `127.0.0.1` inside the container will reject forwarded traffic arriving from the host via `-p`.

### 3. `EXPOSE` (Dockerfile) vs `-p` (`docker run`)
* `EXPOSE 80` in a `Dockerfile` is **documentation/metadata only**—it does not open the port on the host.
* You still need `-p 8965:80` when running the container, or `-P` (`--publish-all`) to map all `EXPOSE`d ports to random available host ports.

### 4. TCP vs UDP Ports
* Docker assumes **TCP** by default (`8965:80` = `8965:80/tcp`).
* For UDP services (DNS, media streaming, custom protocols), specify `/udp`:
  ```sh
  docker run -d -p 5353:53/udp my-dns-server


  # Docker Ports: How They Work, Edge Cases & Interview Guide

## 1. What a Port Is in Docker
A **port** is a numbered network endpoint (`0` to `65535`) used by processes to send and receive network traffic.

Inside Docker, there are two separate port namespaces:
* **Container port:** The port your application listens on **inside** its own isolated network namespace (for example, `80` for Nginx or `2368` for Ghost).
* **Host port:** The port on **your machine** (or VM) where external traffic from your browser, other local apps, or the outside network arrives.

By default, containers are isolated—publishing a port explicitly maps a host port to a container port so traffic can cross from the host into the container.

## 2. How Port Publishing Works (`-p` / `--publish`)
Use `-p <host_port>:<container_port>` with `docker run` to forward traffic from the host to the container:

```sh
docker run -d -p 8965:80 docker/getting-started:latest
