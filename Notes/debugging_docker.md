# Docker Debugging, Monitoring & Resource Limits Notes

When containers run in detached mode (`-d`), you need a repeatable toolkit to inspect failures, track live resource pressure, inspect processes inside a container, and cap runaway workloads before they degrade your host (or WSL 2 / Linux VM).

---

## 1. Mental Model: Which Tool Answers Which Question?

| Tool / Flag | Scope | Primary Question Answered |
| :--- | :--- | :--- |
| **`docker logs`** | Container stdout / stderr | What did the app print, crash with, or log over time? |
| **`docker stats`** | Container-level metrics | How much CPU, RAM (`MEM USAGE / LIMIT`), PIDs, net I/O, and block I/O is it using right now? |
| **`docker top`** | Processes inside container | Which exact OS processes (`ps` fields) are running inside this container? |
| **`--cpus` / `--memory`** | Host-enforced caps | How do I stop a container from starving CPU cores or exhausting host RAM? |

---

## 2. `docker logs` — Reading Detached Container Output

Syntax:
```sh
docker logs [OPTIONS] CONTAINER
```
`CONTAINER` can be a container **name** or **ID**.

### Practice Lab: Streaming & Tailing Logs
```sh
# 1. Start a detached Alpine container that logs a timestamp every second
docker run -d --name logdate alpine sh -c 'while true; do echo "LOGGING: $(date)"; sleep 1; done'

# 2. Confirm the container ID and status
docker ps

# 3. Print existing logs (re-running shows newly appended lines)
docker logs logdate

# 4. Stream logs live (exit with Ctrl+C)
docker logs -f logdate

# 5. Show only the most recent 5 lines
docker logs --tail 5 logdate
```

### Useful `docker logs` Flags
- `-f` / `--follow`: Stream new output continuously.
- `--tail N`: Show only the last `N` lines.
- `-t` / `--timestamps`: Prefix each line with an RFC3339 timestamp.
- `--since` / `--until`: Filter by relative duration (e.g., `10m`) or timestamp.

### Cleanup
```sh
docker stop logdate && docker rm logdate
```

---

## 3. `docker stats` — Live Container Resource Usage

Syntax:
```sh
docker stats [OPTIONS] [CONTAINER...]
```
Streams a live table of **CPU %**, **Memory usage / limit & %**, **Net I/O**, **Block I/O**, and **PIDs**. Exit with `Ctrl+C`.

### Practice Lab: Simulating CPU & Memory Pressure
```sh
# 1. CPU stress on 2 worker cores (auto-exits after 10m as a safety guard)
docker run -d --name cpu-stress alexeiled/stress-ng --cpu 2 --timeout 10m

# 2. Memory stress allocating ~1 GiB (auto-exits after 10m)
docker run -d --name mem-stress alexeiled/stress-ng --vm 1 --vm-bytes 1G --timeout 10m

# 3. Watch live resource usage across running containers (Ctrl+C to exit)
docker stats
```

### Practical Note
- On a laptop or shared dev VM (such as a WSL 2 / Linux environment), a `1G` allocation or multi-core CPU spike can noticeably slow down other tasks—always keep timeouts or clean up right after testing.

---

## 4. `docker top` — Inspecting Processes Inside a Container

Syntax:
```sh
docker top CONTAINER [ps OPTIONS]
```
Unlike `docker stats` (aggregate container counters), `docker top` shows the actual processes running inside the container's PID namespace (mapped from the host kernel).

### Practice Lab: Comparing Stress Processes
```sh
docker top cpu-stress
docker top mem-stress
```
- With `--cpu 2`, you'll see multiple worker processes driving CPU usage (check the `C` / processor utilization column).
- With `--vm 1`, you'll see the memory worker process pattern rather than two CPU-burning loops.

### Cleanup Before Next Lab
```sh
docker rm -f cpu-stress mem-stress
```

---

## 5. Resource Limits — Capping CPU & Memory on `docker run`

When you cannot immediately patch an application—or want strict multi-tenant guardrails—enforce limits at the container runtime layer:
- `--cpus`: Caps CPU quota (e.g., `"0.25"` ≈ 1/4 of a CPU core across the period).
- `--memory` (or `-m`): Sets the hard memory limit (e.g., `512m`, `1g`).

### Flag Placement Rule (Crucial!)
```sh
docker run -d --cpus="0.25" --name cpu-stress alexeiled/stress-ng --cpu 2 --timeout 10m
#          ^^^^^^^^^^^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^^^^^^^
#          Docker daemon/run flags      Image + tag       Args passed to stress-ng
```
- Flags **before** the image name configure Docker (`--cpus`, `--memory`, `--name`, `-d`).
- Arguments **after** the image name go to the container's entrypoint/command (`--cpu 2 --timeout 10m`).

### Verify the Cap
```sh
docker stats cpu-stress
```
Even though `stress-ng` requests `--cpu 2`, total CPU consumption stays throttled around `0.25` core (~25% of one core).

### Final Cleanup
```sh
docker rm -f cpu-stress
```

---

## 6. Quick Troubleshooting Checklist
- **Empty `docker logs`:** App may buffer stdout (common in Python without `-u` / `PYTHONUNBUFFERED=1`) or write to a log file instead of stdout/stderr.
- **Container killed unexpectedly under memory pressure:** Check `docker inspect --format='{{.State.OOMKilled}}' <container>`—hitting `--memory` can trigger the Linux OOM killer.
- **Name already in use (`cpu-stress`):** Remove the old container with `docker rm -f cpu-stress` before re-running.
