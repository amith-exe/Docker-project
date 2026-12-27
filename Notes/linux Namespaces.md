# Linux Namespaces: Definitions, Use Cases, Examples & Interview Notes

## 1. Definition: Linux Namespace vs. C++ `namespace`
* **C++ `namespace`:** A **compile-time naming scope** that prevents symbol collisions (`std::cout` vs. `my_lib::cout`). It has zero runtime isolation.
* **Linux namespace:** A **runtime kernel isolation mechanism** that gives a process (or group of processes) its own *private view* of a global kernel resource—such as PIDs, network interfaces, mounts, or hostnames—while still sharing the host kernel.

Think of it as **resource virtualization at the OS level**: two processes can both see PID `1`, have their own `eth0`, or mount different filesystems without colliding.

---

## 2. Why You Need Linux Namespaces
1. **Prevent collisions on multi-tenant hosts:** Run multiple apps, workers, or sandboxes on one machine without conflicting ports, hostnames, or mount paths.
2. **Container ergonomics:** Make a process behave as if it owns a clean machine (its own init/PID 1, loopback, and filesystem layout).
3. **Defense-in-depth (with limits):** Shrink what a compromised process can *see* or *touch*—though namespaces alone are **not** a full VM boundary because the kernel is shared.

### Namespaces vs. `cgroups` (Don't Mix Them Up)
| Mechanism | Controls | Example |
| :--- | :--- | :--- |
| **Namespaces** | **What you can see** (isolation/view) | Private `net` stack, separate PID `1`, isolated mounts |
| **cgroups** | **How much you can use** (resource limits) | CPU quota, memory cap, I/O throttling |

---

## 3. Core Linux Namespace Types & Docker Mapping

| Namespace | Flag / Kernel Type | What It Isolates | Docker / Container Effect |
| :--- | :--- | :--- | :--- |
| **Mount** | `mnt` (`CLONE_NEWNS`) | Filesystem mount table | Image layers and `-v` volumes stay scoped to the container |
| **PID** | `pid` (`CLONE_NEWPID`) | Process IDs & process tree | App can be PID `1` inside while having another PID on the host |
| **Network** | `net` (`CLONE_NEWNET`) | Interfaces (`lo`, `eth0`), IPs, routes, ports | Two containers can bind port `80`; `--network none` leaves only `lo` |
| **UTS** | `uts` (`CLONE_NEWUTS`) | Hostname & NIS domain name | `--hostname` changes the container's name without touching the host |
| **IPC** | `ipc` (`CLONE_NEWIPC`) | System V IPC & POSIX message queues | Shared-memory segments don't leak across isolated workloads |
| **User** | `user` (`CLONE_NEWUSER`) | UID/GID mappings | Root (`0`) inside a namespace can map to an unprivileged host UID |
| **Cgroup** | `cgroup` (`CLONE_NEWCGROUP`) | Cgroup hierarchy visibility | Hides the host's full control-group layout from the process |
| **Time** | `time` (`CLONE_NEWTIME`) | Clocks/offsets (newer kernels) | Per-namespace monotonic/boottime offsets where supported |

---

## 4. When to Use Namespaces (and When Not To)

### Good Use Cases
* **Building containers & runtimes:** Docker, containerd, Podman, and custom OCI-style sandboxes.
* **CI/CD & build isolation:** Keeping build artifacts, mounts, or test daemons from polluting the host.
* **Network labs & routing sims:** Testing interfaces, bridges, or namespaces without reconfiguring your main OS (handy alongside tools like GNS3 or local Linux labs).
* **Rootless / unprivileged experiments:** Testing UID remapping (`user` namespace) before deploying services.

### When Not to Rely on Namespaces Alone
* **Strict multi-tenant security boundaries:** Untrusted code or hostile kernels call for stronger isolation (microVMs/Kata/Firecracker, hardware VMs, seccomp, AppArmor/SELinux, read-only rootfs, non-root users).
* **Resource fairness:** Use `cgroups` (and Docker `--memory` / `--cpus`) to stop noisy neighbors.

---

## 5. Hands-On Examples

### Example A: Inspect Existing Namespaces on Your Host
```sh
# List active namespaces and owning processes
lsns

# Compare PID 1 (host init/systemd) namespace inodes
ls -l /proc/1/ns
```

### Example B: Play With `unshare` (No Docker Required)
`unshare` creates new namespaces for a command so you can observe isolation directly:

```sh
# 1. Private UTS namespace (hostname change stays inside the subshell)
sudo unshare --uts sh -c 'hostname lab-box; hostname'
hostname   # Still shows your host's real hostname

# 2. Private network namespace (only loopback lo exists)
sudo unshare --net sh -c 'ip link; ip addr'

# 3. Private PID namespace (--fork is required so the child becomes PID 1)
sudo unshare --pid --fork --mount-proc sh -c 'echo "PID inside: $$"; ps aux'
```

### Example C: Compare Host vs. Container Namespaces
```sh
# Start a small container
docker run -d --name ns-demo nginx:alpine

# Find the container's main host-side PID
PID=$(docker inspect --format '{{.State.Pid}}' ns-demo)
echo "Host PID: $PID"

# Compare namespace symlinks (different inodes = isolated namespaces)
ls -l /proc/1/ns/net /proc/$PID/ns/net
ls -l /proc/1/ns/uts /proc/$PID/ns/uts

# Clean up
docker rm -f ns-demo
```

---

## 6. Common Pitfalls & Gotchas
* **Forgetting `--fork` with `--pid`:** `unshare --pid` alone does not automatically put the *current* shell into the new PID view unless a forked child runs inside it.
* **Host-side visibility:** Even when a container has its own `pid` namespace, the host kernel still sees the underlying processes in `/proc` (subject to permissions).
* **Assuming `user` namespace is always enabled everywhere:** Distros, kernels, and rootless setups vary in configuration; verify before depending on it in production.

---

## 7. Interview-Ready Answers

### "What is a Linux namespace, and how does it differ from a C++ `namespace`?"
A C++ `namespace` is a compile-time naming scope that avoids identifier collisions. A Linux namespace is a kernel runtime feature that gives processes isolated views of system resources—like PIDs, network stacks, mounts, and hostnames—while sharing the host OS kernel.

### "How do Docker containers use namespaces?"
Docker combines namespaces for isolation (such as `net` for ports/interfaces, `pid` for process trees, `mnt` for filesystems, and `uts` for hostnames) with `cgroups` for CPU/memory limits and layered filesystems for images.

### "Are namespaces a security boundary on their own?"
No. They limit visibility and reduce accidental interference, but because containers share the host kernel, strong security still requires `cgroups`, dropped capabilities, seccomp/MAC policies, non-root execution, or VM-level isolation for untrusted workloads.

## Without Namespaces vs. With Namespaces (Concrete Examples)

### 1. Network (`net`): Port & Interface Collisions
* **Without a `net` namespace:** Two web servers on the same host try to bind `0.0.0.0:80`. The second one fails with `address already in use`, and any `ip addr` or firewall rule change affects the whole machine.
* **With a `net` namespace:** Server A (`web1`) and Server B (`web2`) each have their own `eth0` and `lo`, so both bind port `80` internally; Docker maps them to separate host ports (`-p 8081:80` and `-p 8082:80`).

### 2. PID (`pid`): Process Visibility & PID 1 Clashes
* **Without a `pid` namespace:** Every process shares one flat PID table. A container app can't act as PID `1` cleanly, and `ps aux` inside it exposes every daemon running on the host (and can let a stray `kill` hit unrelated processes).
* **With a `pid` namespace:** Inside the container, the app is PID `1` and only sees its own child processes, while the host kernel still tracks it under a host PID (e.g., `4821`).

### 3. Mount (`mnt`): Filesystem & Volume Leaks
* **Without a `mnt` namespace:** Mounting `/var/lib/ghost/content` or swapping `/usr/share/nginx/html/index.html` alters the host's mount table directly, risking broken paths or accidental overwrites across apps.
* **With a `mnt` namespace:** Mounts stay scoped to that process tree—two containers can mount different files at the exact same path without clobbering each other or the host.

### 4. UTS (`uts`): Hostname Collisions
* **Without a `uts` namespace:** Running `hostname api-worker` inside a job renames the entire Linux machine, breaking SSH prompts, logs, and monitoring agents.
* **With a `uts` namespace:** `hostname api-worker` only changes the name inside that namespace; the host keeps its real hostname.

### Quick Terminal Check (`unshare`)
```sh
# Compare host hostname vs. isolated UTS namespace
hostname
sudo unshare --uts sh -c 'hostname isolated-node; hostname'
hostname   # Unchanged on the host
