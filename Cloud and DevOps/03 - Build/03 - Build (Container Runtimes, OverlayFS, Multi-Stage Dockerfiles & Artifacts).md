---
title: "Stage 03 — Build: Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts"
course: "INT378: Advancements in Cloud and DevOps"
devops_cycle_phase: "03 - Build"
category: "devops-cycle-handbook"
hub: "[[00 - DevOps Master Hub & Study Itinerary]]"
previous_phase: "[[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]]"
next_phase: "[[04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT)]]"
code_templates:
  - "code/lab04-docker/Dockerfile"
  - "code/lab04-docker/app.py"
  - "code/lab04-docker/requirements.txt"
  - "code/lab04-docker/.dockerignore"
course_outcomes:
  - CO1
  - CO2
  - CO5
labs_included:
  - "Lab 04: Docker Architecture, Containerization & Docker Hub Lifecycle"
tags:
  - devops-cycle/build
  - docker
  - overlayfs
  - runc-syscalls
  - multi-stage-dockerfile
  - buildkit-cache
  - nginx-packaging
status: "completed"
last_updated: 2026-12-01
---

# Stage 03 — Build: Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts

> [!IMPORTANT] Where You Are in the DevOps Cycle: **BUILD**
> In the **Build** phase, raw source code from Stage 02 is compiled, bundled with deterministic dependencies, packaged inside **immutable OCI container images** (or Serverless artifacts), and cached cleanly for speed. To write razor-thin, fast-building, hacker-proof `Dockerfile`s, you must first understand what `docker build` and `docker run` actually do inside the **Linux kernel (`namespaces`, `cgroups`, `OverlayFS`, `runc`)**—followed by our **4-Level Incremental `Dockerfile` Ladder**, **Nginx Reverse Proxy packaging**, and **complete Lab 04 walkthrough**.

---

## Part 1: Virtualization vs. Kernel Container Isolation

### 1.1 Virtual Machines vs. OCI Containers

```mermaid
flowchart TD
    subgraph VM_Stack["Virtual Machine Architecture (Type 1 Hypervisor)"]
        App1["App A"] --> Libs1["Libs"] --> GOS1["Full Guest Linux OS Kernel (GBs RAM)"]
        App2["App B"] --> Libs2["Libs"] --> GOS2["Full Guest Windows Kernel"]
        GOS1 & GOS2 --> Hyp["Hypervisor (Nitro / KVM)"] --> HW1["Physical Hardware"]
    end

    subgraph Cont_Stack["Container Architecture (Shared Host Kernel)"]
        CApp1["App A"] --> CLibs1["Libs"]
        CApp2["App B"] --> CLibs2["Libs"]
        CLibs1 & CLibs2 --> OCI["OCI Runtime (runc / containerd)"]
        OCI --> Prim["Linux Kernel Primitives:<br>Namespaces + cgroups + OverlayFS"] --> HW2["Physical Hardware"]
    end
```

- **Virtual Machines**: Emulate physical CPUs/disks and boot an entire **Guest OS kernel** per instance (500 MB–2 GB RAM overhead, 1–5 min boot latency, hardware ring isolation).
- **Containers**: Do **NOT** contain a guest OS! A container is simply a **standard Linux process** running directly on the host kernel, sandboxed in milliseconds with megabyte footprints.

### 1.2 The 3 Kernel Pillars: Namespaces, `cgroups` & OverlayFS

#### 1. The 7 Linux Namespaces (Control *Visibility*)
| Namespace | C Syscall Flag | What It Isolates | Concrete Effect Inside Container |
|---|---|---|---|
| **`pid`** | `CLONE_NEWPID` | Process ID tree | Container app thinks it is **`PID 1`**; cannot see or kill host processes. |
| **`net`** | `CLONE_NEWNET` | Network stack | Isolated `eth0` (`172.17.0.2`), `lo`, routing tables, and `iptables`. |
| **`mnt`** | `CLONE_NEWNS` | Mount points | Isolated `/` root tree; host filesystem invisible unless explicitly bind-mounted. |
| **`ipc`** | `CLONE_NEWIPC` | Shared memory | Isolates POSIX queues and shared memory segments. |
| **`uts`** | `CLONE_NEWUTS` | Host/Domain names | Independent hostname (`web-01`) inside container. |
| **`user`** | `CLONE_NEWUSER` | UID/GID tables | Maps container UID `0` (root) safely to unprivileged host UID `10001`. |
| **`cgroup`** | `CLONE_NEWCGROUP` | cgroup hierarchy view | Container sees only its own resource limits. |

*Core C Syscalls*: `clone()` spawns a process inside fresh namespaces; `unshare()` detaches namespaces; **`setns()`** joins an existing container's namespaces (literally what `docker exec -it <id> sh` invokes!).

#### 2. Control Groups (`cgroups` — Control *Consumption* under `/sys/fs/cgroup/`)
Prevents the **"Noisy Neighbor"** bug where one memory-leaking container crashes the entire host:
- **CPU CFS Quotas**: Inside `/sys/fs/cgroup/cpu/`, `cpu.cfs_period_us = 100000` (100ms). Running `docker run --cpus="1.5"` sets `cpu.cfs_quota_us = 150000`, allowing $150\text{ ms}$ of aggregate CPU execution per $100\text{ ms}$ interval before kernel throttling kicks in.
- **Memory Limits & OOM Killer**: Exceeding `-m 512m` flushes page caches; if RAM remains saturated, the kernel's **OOM Killer** scores processes and issues an uncatchable **`SIGKILL`** (**Exit Code `137`**) instantly.

#### 3. OverlayFS Union Mounts (How Docker Image Layers Work)

```mermaid
flowchart TD
    subgraph Overlay["OverlayFS Unified Mount (/var/lib/docker/overlay2)"]
        Merged["MergedDir (/): Unified View Seen by Container Process"]
        Upper["UpperDir (Read-Write Layer): Ephemeral container writes & CoW edits"]
        Work["WorkDir: Atomic kernel scratch directory"]
        subgraph Lower["LowerDir (Immutable Read-Only Image Layers)"]
            L3["Layer 3: COPY app.py ."]
            L2["Layer 2: RUN pip install -r requirements.txt"]
            L1["Layer 1: FROM python:3.11-alpine"]
        end
        Upper & Lower --> Merged
    end
```
- **Read**: Searches top-down (`UpperDir` $\to$ `L3` $\to$ `L2` $\to$ `L1`); returns first match.
- **Modify Existing File (Copy-on-Write / CoW)**: Editing `/etc/nginx/nginx.conf` (in read-only `L1`) copies that file up into `UpperDir` first and modifies the copy—100 containers share `L1` on disk with zero duplication!
- **Delete File (Whiteout Devices)**: To "delete" a lower-layer file, OverlayFS places a **`0/0` character Whiteout device** inside `UpperDir` masking it from `MergedDir`.

---

## Part 2: Container Engine Internals, Syscalls & Breakout Security

### 2.1 Engine Architecture & Container Lifecycle (`dockerd` $\to$ `containerd` $\to$ `runc`)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant CLI as docker CLI
    participant Daemon as dockerd (/var/run/docker.sock)
    participant Cont as containerd (gRPC)
    participant Shim as containerd-shim
    participant Runc as runc (OCI Runtime)
    participant Kernel as Linux Kernel

    Dev->>CLI: docker run -d -p 8080:5000 app
    CLI->>Daemon: HTTP REST over /var/run/docker.sock
    Daemon->>Cont: Pull image layers & create task (gRPC)
    Cont->>Shim: Spawn persistent containerd-shim per container
    Shim->>Runc: Execute runc create (OCI bundle: config.json + rootfs/)
    Runc->>Kernel: 1. clone(CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWNS...)
    Runc->>Kernel: 2. Bind PID to /sys/fs/cgroup/ limits
    Runc->>Kernel: 3. pivot_root(new_rootfs, put_old) + umount2(put_old, MNT_DETACH)
    Runc->>Kernel: 4. capset() drops CAP_SYS_ADMIN & prctl(PR_SET_SECCOMP) BPF filter
    Runc->>Kernel: 5. setuid(1001) -> execve("/app/python", ...)
    Runc-->>Shim: runc EXITS! (Shim stays alive holding stdio pipes & exit codes!)
```

- **Why `containerd-shim` Exists**: Because `runc` exits the moment your app spawns, `containerd-shim` stays alive as the container's parent (`wait()` reaper + stdio pipe holder), letting you restart or upgrade `dockerd` without killing live production containers!
- **Why `pivot_root()` Beats Legacy `chroot()`**: `chroot()` only changes the apparent `/` path while open parent file descriptors (`open("..")`) allow instant root escapes! `pivot_root()` + `umount2(MNT_DETACH)` swaps the kernel VFS mount tree globally and detaches the host root completely.

### 2.2 Container Lifecycle State Transitions

```mermaid
stateDiagram-v2
    [*] --> Created: docker create
    Created --> Running: docker start
    [*] --> Running: docker run
    Running --> Paused: docker pause (cgroups freezer)
    Paused --> Running: docker unpause
    Running --> Stopped: docker stop (SIGTERM -> 10s grace -> SIGKILL)
    Running --> Dead: OOM Killer / Crash (Exit 137)
    Stopped --> Running: docker start
    Stopped --> [*]: docker rm
```

### 2.3 Hardening Boundaries & The 3 Classic Container Escapes ("Rabbit Hole 02")

1. **Defense 1 — Linux Capabilities (`<linux/capability.h>`)**: Linux splits root (`UID 0`) into ~40 discrete capabilities. Docker **drops** `CAP_SYS_ADMIN` (mounting disks/cgroups), `CAP_SYS_MODULE` (loading kernel `.ko` drivers), `CAP_SYS_RAWIO` (`/dev/mem`), and `CAP_SYS_PTRACE` by default.
2. **Defense 2 — Seccomp BPF Syscall Filtering**: Linux exposes ~450 syscalls; apps need ~50. Docker loads a **Berkeley Packet Filter** returning `EPERM` on ~44 dangerous syscalls (`reboot`, `kexec_load`, `swapon`, `ptrace`, `chroot`).
3. **Classic Breakout #1 — Mounting `/var/run/docker.sock`**:
   Running `docker run -v /var/run/docker.sock:/var/run/docker.sock ...` in CI allows any container to call the host's root `dockerd` API (`docker run -v /:/host alpine chroot /host`), obtaining **unrestricted host bare-metal root**. Use **Docker Buildx / Google Kaniko / Buildah** rootlessly in untrusted multi-tenant CI!
4. **Classic Breakout #2 — `--privileged` & `cgroups v1 release_agent`**:
   `--privileged` disables Seccomp, AppArmor, and restores all 40 capabilities. An attacker mounts the host cgroup inside the container, sets `notify_on_release = 1`, points `release_agent` at an arbitrary shell script `/cmd`, and triggers cgroup exit—executing `/cmd` **as root in the host OS namespace**!
5. **Classic Breakout #3 — CVE-2019-5736 (`runc` Binary Overwrite)**:
   Older `runc` retained a readable FD to `/proc/self/exe` during `docker exec`, allowing compromised root containers to overwrite the host's `/usr/bin/runc` binary. Patched via anonymous in-memory copies (`memfd_create`).

---

## Part 3: Web Server & Reverse Proxy Packaging (`Nginx` Ladder)

Microservices packaged inside containers (Gunicorn, Django, Node/Express) should **never face clients directly** without an async `epoll` Reverse Proxy (**Nginx** or AWS **ALB**) buffering slow mobile connections and terminating TLS!

### Progressive `nginx.conf` Ladder (Level 1 $\to$ Level 3)
- **Level 1 (Static Site)**: `listen 80; root /usr/share/nginx/html; try_files $uri $uri/ =404;`
- **Level 2 (Reverse Proxy + Keepalive)**:
  ```nginx
  upstream api_backend { server 127.0.0.1:8000; keepalive 32; }
  server {
      listen 80;
      location / {
          proxy_pass http://api_backend;
          proxy_http_version 1.1;
          proxy_set_header Connection "";
          proxy_set_header Host $host;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      }
  }
  ```
- **Level 3 (Hardened Production TLS + Rate Limiting + Healthcheck Log Filtering)**:
  Adds `limit_req_zone $binary_remote_addr zone=api:10m rate=20r/s`, HTTP `301 -> https://`, `ssl_protocols TLSv1.2 TLSv1.3;`, `proxy_read_timeout 30s;`, and `location /healthz { access_log off; return 200 "ok"; }` (preventing `/healthz` logs from wasting CloudWatch $\$0.50\text{/GB}$ ingestion!).

---

## Part 4: Incremental `Dockerfile` & Build Caching Mastery

### 4.1 How Docker Layer Caching Works
Every `FROM`, `RUN`, `COPY`, `ADD` instruction appends a read-only tar layer hashed by SHA-256. **Rule of Cache Invalidation**: If layer $K$ changes (e.g., a 1-line edit to `app.py`), **layer $K$ AND every subsequent layer $K+1, K+2 \dots$ rebuilds from scratch!** Therefore, always order instructions from **least frequently changing** (OS packages) $\to$ **dependency lockfiles** $\to$ **frequently changing source code**.

---

### 4.2 The 4-Level Progressive `Dockerfile` Ladder

#### Level 1 — The Naive Beginner `Dockerfile` (~950 MB, Slow Cache, Insecure!)
```dockerfile
FROM python:3.11
WORKDIR /app
COPY . .                           # ERROR 1: Changing 1 line in app.py busts pip cache below!
RUN pip install -r requirements.txt
CMD python app.py                  # ERROR 2: Runs as UID 0 root & /bin/sh swallows SIGTERM!
```
*Why Level 1 fails production:* Image is ~950 MB (contains GCC, docs, headers, curl CVEs), leaks `.git` & `.env` if `.dockerignore` is missing, rebuilds pip wheels on every commit, and hangs 10s on `docker stop`.

#### Level 2 — Layer-Cache Split + `.dockerignore` + JSON Exec Form
Create **`.dockerignore`** (`code/lab04-docker/.dockerignore`) first so `.git/`, `__pycache__/`, `.env`, and `*.pem` are never uploaded to the Docker build daemon!
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .            # Cached unless requirements.txt actually changed!
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .                      # Source edits only invalidate THIS fast final layer!
EXPOSE 5000
CMD ["python", "app.py"]           # JSON exec array puts Python directly at PID 1 (no /bin/sh wrapper)
```

#### Level 3 — BuildKit Cache Mounts & Distroless/Multi-Stage Separation
Heavy compilers (`gcc`, `musl-dev`, `libffi-dev`, `typescript`, `vite`) are needed *only* at compile time, **never at runtime**! **Multi-stage builds** compile in Stage 1 (`AS builder`), copy *only* compiled wheels/binaries into a clean minimal runtime in Stage 2, and discard Stage 1 completely!

For compiled Go/Rust binaries or maximal hardening, swap Stage 2 to **Google Distroless** (`gcr.io/distroless/static-debian12`)—containing **zero shells (`/bin/sh`), zero `apt/apk`, zero `curl`**, cutting CVE counts near zero!
```dockerfile
# Example BuildKit cache mount (persists pip wheel cache across CI runs cleanly!)
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/install -r requirements.txt
```

#### Level 4 — Complete Hardened Production Multi-Stage (`code/lab04-docker/Dockerfile`)
Inspect the runnable production `Dockerfile` in `03 - Build/code/lab04-docker/Dockerfile`:
```dockerfile
# Stage 1: Build & Dependencies stage (Discarded from final artifact!)
FROM python:3.11-alpine AS builder
WORKDIR /app
RUN apk add --no-cache gcc musl-dev libffi-dev
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# Stage 2: Minimal Hardened Non-Root Runtime (~55 MB total!)
FROM python:3.11-alpine
WORKDIR /app

# Create unprivileged user UID 1001 (Least Privilege Defense)
RUN addgroup -g 1001 -S appgroup && \
    adduser -u 1001 -S appuser -G appgroup

# Copy ONLY compiled libraries from Stage 1 + source code
COPY --from=builder /install /usr/local
COPY --chown=appuser:appgroup app.py .

USER 1001
EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:5000/health || exit 1

CMD ["python", "app.py"]
```

### 4.3 CI Build Caching & Serverless Artifact Packaging (`SAM template.yaml`)
- **CI Ephemeral Runner Caching**: Local runners vanish after each job. Persist BuildKit layer caches externally using `cache-from: type=gha` / `cache-to: type=gha,mode=max` (GitHub Actions) or `caches: [docker]` (Bitbucket Pipelines) or ECR registry layer caching (`type=registry,ref=ecr/app:buildcache`). Always pair with lockfile caching keyed on `${{ hashFiles('**/pnpm-lock.yaml') }}`.
- **Immutable Tagging Rule**: Never build/push `:latest`—tag every artifact with **`sha-<7-char-commit>`** + SemVer (`v2.1.4`) so rollbacks map uniquely to exact code commits!

---

## Part 5: Unabridged Lab 04 Walkthrough (`code/lab04-docker/`)

```mermaid
flowchart LR
    Src["app.py + requirements.txt + Dockerfile"] -->|"docker build"| Img["Local Image<br>int378-webapp:1.0 (<60 MB)"]
    Img -->|"docker run -p 8080:5000"| Cont["Running Container (Non-Root UID 1001)"]
    Img -->|"docker push"| Hub[("Docker Hub Registry")]
    Hub -->|"docker pull (2nd system)"| Rem["Remote Deployment Verified"]
```

### Step 1: Inspect Application & Build Optimized Multi-Stage Image
Navigate to `03 - Build/code/lab04-docker/` containing `app.py` (Python Flask app exposing `/` and `/health`), `requirements.txt`, `.dockerignore`, and the Level 4 `Dockerfile`.
```bash
cd "Stage 03 - Build" 2>/dev/null || cd "03 - Build/code/lab04-docker"

# Build the multi-stage image and verify tiny Alpine footprint (< 60 MB)
docker build -t int378-webapp:1.0 .
docker images | grep int378-webapp
```

### Step 2: Execute Container Lifecycle, Port Mapping & Volume Persistence
Containers run in an isolated network namespace (`172.17.0.2`). Mapping `-p 8080:5000` binds host port `8080` $\to$ container port `5000` via `iptables DNAT`.
```bash
# 1. Start container detached
docker run -d --name lab04-web -p 8080:5000 int378-webapp:1.0

# 2. Verify running state, health status, & non-root UID 1001 enforcement
docker ps
docker exec lab04-web id       # Expected: uid=1001(appuser) gid=1001(appgroup)
docker inspect lab04-web --format '{{.State.Health.Status}}'

# 3. Query endpoints & live resource metrics
curl -s http://localhost:8080/ | jq .
curl -s http://localhost:8080/health
docker stats --no-stream lab04-web
docker logs lab04-web

# 4. Persistence Test: Ephemeral writes inside UpperDir vanish on docker rm;
# Use named Docker Volumes (-v app_data:/data) for stateful persistence!
docker run -d --name vol-demo -v lab04_vol:/data alpine sleep 60
docker rm -f vol-demo && docker volume inspect lab04_vol
```

### Step 3: Push to Docker Hub & Pull onto Target System
```bash
docker login
docker tag int378-webapp:1.0 <YOUR_DOCKERHUB_USER>/int378-webapp:1.0
docker push <YOUR_DOCKERHUB_USER>/int378-webapp:1.0

# Simulate remote server pulling fresh image:
docker rm -f lab04-web && docker rmi int378-webapp:1.0 <YOUR_DOCKERHUB_USER>/int378-webapp:1.0
docker pull <YOUR_DOCKERHUB_USER>/int378-webapp:1.0
docker run -d --name remote-verify -p 8081:5000 <YOUR_DOCKERHUB_USER>/int378-webapp:1.0
curl -s http://localhost:8081/health
```

### Step 4: Cleanup
```bash
docker rm -f remote-verify
docker volume rm lab04_vol
docker system prune -f
```

---

## Part 6: Stage 03 High-Yield Interview & Exam Q&A

1. **Q: Explain how `OverlayFS` allows 100 containers to run from one image without 100x disk duplication, and how deleting a file works.**
   - *Answer*: OverlayFS stacks immutable read-only image layers (`LowerDir`) beneath one thin per-container read-write layer (`UpperDir`) exposed as `MergedDir`. All 100 containers share `LowerDir` cleanly; editing a lower file triggers Copy-on-Write (`CoW`) to `UpperDir`, and deleting a lower file creates a `0/0` **Whiteout device** in `UpperDir` masking it without mutating the underlying image.
2. **Q: Why does placing `COPY . .` above `RUN pip install` ruin CI build speeds, and how do Multi-Stage Builds + `.dockerignore` fix image size and security?**
   - *Answer*: Docker caches layers linearly from top to bottom. Placing `COPY . .` before `pip install` busts the dependency layer on every 1-line Python edit. Copying `requirements.txt` first preserves pip caches cleanly; `.dockerignore` stops `.git`/`.env` secrets from leaking into build contexts; and Multi-Stage builds discard heavy GCC compilers/headers (`800 MB+`) from the final runtime image (`< 60 MB`).
3. **Q: What does `runc` actually execute when starting a container, and why is `pivot_root` safer than `chroot`?**
   - *Answer*: Reading an OCI bundle (`config.json` + `rootfs/`), `runc` calls `clone()` with 7 namespace flags, registers the PID in `/sys/fs/cgroup`, runs `pivot_root()` + `umount2(MNT_DETACH)` to swap VFS root mounts cleanly, drops capabilities (`capset`), applies a **Seccomp BPF** syscall filter, switches to non-root UID, and runs `execve()`. Unlike `chroot`, `pivot_root` leaves zero open host directory descriptors for escapes.
4. **Q: Why is `containerd-shim` critical in the Docker runtime stack?**
   - *Answer*: `runc` exits right after spawning the container binary. `containerd-shim` stays alive per container to hold `stdin`/`stdout`/`stderr` pipes, act as parent reaper, and report exit codes—allowing `dockerd` daemon upgrades or crashes without taking down live production containers.
5. **Q: Why put Nginx in front of Gunicorn or Node.js inside container stacks?**
   - *Answer*: Application servers consume large RAM per worker and block on slow client uploads (**Slowloris**). Nginx uses an asynchronous `epoll()` event loop handling tens of thousands of slow sockets in megabytes, terminates TLS, buffers payloads, and hands complete HTTP requests instantaneously over keep-alive pools to backend workers.
6. **Q: Explain two container escape vectors and how you lock them down.**
   - *Answer*: (1) Mounting `/var/run/docker.sock` gives unauthenticated root REST control over `dockerd` to mount host `/`—fix using rootless **Kaniko/Buildah**. (2) Running `--privileged` disables Seccomp/AppArmor and grants `CAP_SYS_ADMIN`, permitting `cgroups v1 release_agent` arbitrary host root code execution—fix via `USER 1001`, `--cap-drop=ALL`, `--read-only`, and Distroless bases.
