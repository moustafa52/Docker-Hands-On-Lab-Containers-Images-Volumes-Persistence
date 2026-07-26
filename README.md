# Docker Hands-On Lab — Containers, Images, Volumes & Persistence

A hands-on Docker lab covering the full lifecycle of containers — from running your first `hello-world` container, through managing Ubuntu/MySQL/Nginx containers, customizing images with `docker commit`, and finally solving the classic container problem: **data persistence** using Docker Volumes.

---

## 📌 Overview

This lab is split into 5 progressive problems, each building on Docker concepts from the previous one. All commands were run on a Linux host (`root@localhost`) with the Docker Engine installed.

| Problem | Focus | Key Commands |
|---|---|---|
| **Problem 1** | First container, lifecycle basics | `docker run`, `docker ps -a`, `docker start`, `docker rm`, `docker rmi` |
| **Problem 2** | Interactive containers & cleanup | `docker run -it`, `docker exec`, `docker container prune` |
| **Problem 3** | Environment variables & databases | `docker run -e`, MySQL container, `docker exec -it ... mysql` |
| **Problem 4** | Port mapping, editing content, custom images | `docker run -p`, `docker cp`, `docker commit` |
| **Problem 5** | Persistent storage | `docker volume create`, `-v` (named volumes), multi-volume mounts |

---

## 🗺️ Big Picture — Container Lifecycle

![docker ps -a showing hello-world exited](images/ChatGPT%20Image%20Jul%2026,%202026,%2009_42_01%20PM.png)

```

**Key idea running through this whole lab:** a container's writable filesystem is **ephemeral** — anything written inside it disappears the moment the container is removed. That's exactly the problem Problem 5 (Volumes) exists to solve.

---

## ⚙️ Prerequisites

- Docker Engine installed and running (`docker` command available, likely via `dnf install docker` or Docker CE on the host used here).
- Root or a user in the `docker` group.
- Internet access to pull images from Docker Hub (`library/ubuntu`, `library/mysql`, `library/nginx`, `library/hello-world`).

---

## 🚀 Problem 1 — Your First Container: `hello-world`

The simplest possible Docker container — it does one thing: print a message confirming Docker is installed correctly, then exit immediately.

![docker ps -a showing hello-world exited](images/Screenshot%202026-02-20%20215431.png)
*`docker ps -a` (the `-a` flag shows **all** containers, including stopped ones — plain `docker ps` only shows running containers) lists a single container, `agitated_sammet` (Docker auto-generates this name since none was given with `--name`), based on the `hello-world` image, running the command `"/hello"`. Its status is **`Exited (0)`** — exit code `0` means the process finished successfully; it's not an error, `hello-world` is *designed* to run once and stop.*

### Cleaning up: start, remove, and delete the image

![docker start, rm, rmi hello-world](images/Screenshot%202026-02-20%20215553.png)
*Three separate lifecycle operations shown back to back:*
- **`docker start bfa4438d4412`** → restarts the *same* exited container by its ID (it prints the container ID back, confirming success). Since `hello-world`'s program just prints text and exits again, this doesn't keep it running — it re-runs and exits immediately again.
- **`docker rm bfa4438d4412`** → deletes the container object entirely (its writable layer, logs, and metadata). After this, the container no longer exists — `docker ps -a` would no longer list it.
- **`docker rmi hello-world`** → deletes the underlying **image** (`hello-world:latest`) from local storage, freeing disk space. Note this only works if **no container** (running or stopped) still references that image — that's exactly why the container had to be removed first with `docker rm`.

> **Why does `docker rm` have to happen before `docker rmi`?** Because a container is built as a thin writable layer on top of a read-only image. As long as any container (even a stopped one) references an image, Docker keeps that image locked to preserve the container's ability to be restarted or inspected. Removing the container releases that reference, only then can the image itself be deleted.

---

## 🚀 Problem 2 — Interactive Containers, Filesystem, and Bulk Cleanup

![docker run -it ubuntu, exploring the filesystem, container prune](images/Screenshot%202026-02-20%20221514.png)
*`docker run -it --name myubuntu ubuntu` starts an **Ubuntu** container in **interactive mode**:*
- `-i` (interactive) keeps STDIN open so you can type commands into the container.
- `-t` (tty) allocates a pseudo-terminal, giving you a proper shell prompt (`root@88f635d23ae1:/#`) instead of a raw, unusable stream.

*Inside the container: `echo docker` simply prints text back (confirming the shell is alive), `touch hello-docker` creates an empty file, and `ls` shows it sitting right alongside the standard Linux root directories (`bin`, `etc`, `home`, `usr`, etc.) — proving this is a **full, isolated filesystem**, separate from the host's.*

*`exit` leaves the container's shell, which — because the container's main process **is** that shell (`/bin/bash`) — causes the container itself to stop (`Exited (0)`), exactly like closing a program's only window closes the whole program.*

**Bulk cleanup with `docker container prune`:**

*After manually removing `myubuntu` with `docker rm myubuntu`, the command `docker container prune` is run — this is a **bulk cleanup** command that removes **every stopped container at once**, instead of removing them one by one with `docker rm`. Docker asks for confirmation first (`Are you sure you want to continue? [y/N]`) since this is a destructive, irreversible action. In this run it reports `Total reclaimed space: 0B` — because `myubuntu` was already manually removed a moment earlier, there was nothing left to prune.*

> **Why does `hello-docker` disappear when the container is removed?** Because that file was written to the container's own writable layer, not to the host or to any external volume. `docker rm` deletes that writable layer completely — this is the exact ephemeral-storage limitation that Docker Volumes (Problem 5) are designed to solve.

---

## 🚀 Problem 3 — Running a Database Container with Environment Variables

![docker run mysql with -e MYSQL_ROOT_PASSWORD, exec into mysql client](images/Screenshot%202026-02-20%20223143.png)
*The first attempt fails:*
```
docker run -d \ --name app-database \ -e MYSQL_ROOT_PASSWORD=P4sSw0rd0! \ mysql:latest
docker: invalid reference format
```
*This error happens because of how the shell line-continuation backslash (`\`) was typed — with a space **before** the backslash on the same line as another flag, Bash doesn't treat it as a proper line continuation, so the whole thing gets mangled into one broken argument. The fix (shown right after) puts each `\` at the true end of its own line with nothing after it:*
```bash
docker run -d \
  --name app-database \
  -e MYSQL_ROOT_PASSWORD=P4sSw0rd0! \
  mysql:latest
```
*This time it works: since the `mysql:latest` image isn't cached locally yet, Docker pulls all of its layers (`Pull complete` × 9, plus 2 downloaded metadata/config layers) from Docker Hub before creating the container.*

**Understanding `-e MYSQL_ROOT_PASSWORD=...`:** the `-e` flag injects an **environment variable** into the container at startup. The official MySQL image is specifically built to read this variable during its first-run initialization script and use it to set the database's root password — this is how you configure a container **without needing to edit any file inside the image**.

**Connecting to the running database:**
```
docker exec -it app-database mysql -u root -p
```
*`docker exec -it` runs a **new command inside an already-running container** (as opposed to `docker run`, which creates a brand-new container). Here it launches the `mysql` client binary that's bundled inside the MySQL image itself, connecting as `root` and prompting for the password we set moments earlier. The session confirms `Server version: 9.6.0 MySQL Community Server`, and `exit` cleanly closes the `mysql` client — importantly, **without stopping the container**, since `docker exec` only affects the specific process it started, not the container's main process (`docker-entrypoint.s...`, visible in `docker ps`).*

> **`docker run` vs `docker exec` — the key distinction:** `docker run` always creates a **new** container from an image. `docker exec` runs an **additional** command inside a container that's **already running** — you'll use this constantly for debugging, inspecting, or interacting with a live container without restarting it.

---

## 🚀 Problem 4 — Port Mapping, Editing Container Content, and Custom Images

### Running Nginx with a published port

![docker run nginx -p 8080:80, edit index.html, docker cp](images/Screenshot%202026-02-20%20224039.png)
*`docker run -d --name mynginx -p 8080:80 nginx` pulls and starts the official **Nginx** web server image. The `-p 8080:80` flag **publishes** container port `80` (Nginx's default HTTP port) onto the **host's** port `8080` — this is what makes the container reachable from outside Docker's internal network at all. Without `-p`, the container's port would only be reachable from other containers on the same Docker network, not from the host's browser.*

*`docker ps` confirms the mapping: `PORTS` column shows `0.0.0.0:8080->80/tcp` — traffic hitting the host on port 8080 (from any interface, `0.0.0.0`) gets forwarded to port 80 inside the container.*

**Customizing the served page without rebuilding the image:**
```bash
echo "<h1>Hello Moustafa - Docker Lab</h1>" > index.html
docker cp index.html myngi​nx:/usr/share/nginx/html/index.html
```
*`docker cp` copies a file **from the host straight into a running container's filesystem** (or vice versa) — no need to `exec` into the container or rebuild anything. This overwrites Nginx's default welcome page with a custom one.*

**Confirming it in the browser:**

![Browser showing "Hello Moustafa - Docker Lab"](images/Screenshot%202026-02-20%20224023.png)
*Visiting `http://192.168.25.128:8080` (the host's IP + the published port) in the browser shows the custom **"Hello Moustafa - Docker Lab"** heading — proof the `docker cp` file swap worked and the port mapping correctly routes host traffic into the container. `ip a` in the terminal alongside also shows the host's real network interfaces (`ens160` on `192.168.25.128/24`) plus Docker's own virtual networking interfaces (`docker0` bridge on `172.17.0.1/16`), which is what containers use internally to reach the outside world.*

### Saving the customization permanently with `docker commit`

![docker commit mynginx-custom, docker images list](images/Screenshot%202026-02-20%20224128.png)
*`docker commit mynginx mynginx-custom` takes a **snapshot of the running container's current filesystem state** (including the edited `index.html`) and saves it as a **brand-new image** called `mynginx-custom:latest`. `docker images` afterward confirms it in the local image list, alongside the original `nginx:latest`, `ubuntu:latest`, and `mysql:latest` images pulled earlier.*

> **Why use `docker commit` instead of just leaving the change inside the running container?** Because a running container's changes are still just as ephemeral as any other container's writable layer — if this specific container is ever removed, that customized `index.html` is lost forever. `docker commit` freezes the current state into a **reusable image**: from now on, any new container started `FROM mynginx-custom` will already have the custom page baked in from the start, with zero extra setup. This is a quick way to prototype a custom image — though in real projects, a proper `Dockerfile` is the reproducible, version-controllable way to achieve the same result.

---

## 🚀 Problem 5 — Solving Persistence with Docker Volumes

This is the core lesson of the whole lab: **prove that container data is lost on removal, then fix it with named Docker Volumes.**

### Step 1 — Proving the problem (data loss without a volume)

![docker exec nginx bash, write custom data, browser test, rm the container](images/Screenshot%202026-02-20%20225004.png)
*Inside the running `mynginx` container, `docker exec -it mynginx bash` opens a shell, and:*
```bash
echo "<h1>Persistent Data - Moustafa</h1>" > /usr/share/nginx/html/index.html
```
*writes new content directly onto the container's filesystem. `exit` leaves the shell (container keeps running, since `exit` here only ends the `bash` process started by `exec`, not the container's main Nginx process). Then:*
```bash
docker rm -f mynginx
```
*forcibly stops **and** removes the container in one command (`-f` = force, skips the need to `docker stop` first). This is the moment of truth: that custom `index.html` — which only ever lived inside `mynginx`'s writable layer — is now **gone forever**, along with the container itself.*

*A fresh container is then started with a **named volume** attached:*
```bash
docker run -d \
  --name mynginx2 \
  -v myvolume:/usr/share/nginx/html \
  -p 9898:80 \
  nginx
```
*The browser screenshot shown alongside confirms the **default** "Welcome to nginx!" page appears again at `http://192.168.25.128:9898` — because the volume (`myvolume`) was brand new and empty at this point, Nginx's own default content simply gets mounted in from the image itself, not any leftover custom page.*

### Step 2 — Creating and inspecting the volume

![docker volume create myvolume, volume ls, conflict, run mynginx2 with volume+port](images/Screenshot%202026-02-20%20225111.png)
*`docker volume create myvolume` creates a **named volume** — a storage area managed entirely by Docker itself (physically stored under `/var/lib/docker/volumes/` on the host, but you never need to know or touch that path directly). `docker volume ls` lists it alongside other existing volumes (`minikube`, and two auto-generated anonymous volumes from earlier in the session).*

*An attempt to `docker run --name mynginx -v myvolume:/usr/share/nginx/html nginx` fails with:*
```
Error response from daemon: Conflict. The container name "/mynginx" is already in use...
```
*— a reminder that container **names** must be unique; the old `mynginx` container (stopped, but not yet removed at that exact point) still held that name. After removing it (`docker rm -f mynginx` from the previous step) and picking a new name (`mynginx2`), the run succeeds cleanly.*

> **Why does the volume solve the data-loss problem?** A named volume exists **completely independently** of any single container's lifecycle. When you mount it with `-v myvolume:/usr/share/nginx/html`, Docker makes that path inside the container actually point to storage that lives **outside** the container entirely. Removing the container (`docker rm`) only deletes the container's own writable layer — it never touches the volume's data. Any *new* container that mounts the *same* volume picks up exactly where the data was left, as if nothing happened.

### Step 3 — Confirming true persistence across full container recreation

![docker exec write to volume, rm container, run mynginx2 with same volume, browser confirms data survived](images/Screenshot%202026-02-20%20225004.png)

*(same screenshot referenced above also demonstrates this — the sequence is: write data → remove container → create a brand-new container attached to the same volume → data is still there.)*

### Step 4 — Multiple named volumes on a single container

![docker volume create html-vol conf-vol, run my-nginx with two -v flags, docker exec + echo, rm, run nginx-volume](images/Screenshot%202026-02-20%20235052.png)
*This step goes further, attaching **two separate named volumes to the same container** at once:*
```bash
docker volume create html-vol
docker volume create conf-vol

docker run -d \
  --name my-nginx \
  -v html-vol:/usr/share/nginx/html \
  -v conf-vol:/etc/nginx/conf.d \
  nginx
```
*`html-vol` persists the served web content, while `conf-vol` persists Nginx's **configuration files** (`/etc/nginx/conf.d`) — separately from each other. This separation matters in real deployments: you might want to update your site's content constantly, while keeping the server's configuration completely stable and versioned separately.*

*After writing custom content (`docker exec -it my-nginx bash` → `echo "<h1>Docker Volume Lab</h1>" > /usr/share/nginx/html/index.html`) and removing the container (`docker rm -f my-nginx`), a new container is started, reattaching **both existing volumes** plus a published port:*
```bash
docker run -d \
  --name nginx-volume \
  -p 8080:80 \
  -v html-vol:/usr/share/nginx/html \
  -v conf-vol:/etc/nginx/conf.d \
  nginx
```

**Final proof — the browser confirms full persistence:**

![Browser showing "Docker Volume Lab" + GitHub repo tab + ip a](images/Screenshot%202026-02-20%20235042.png)
*Visiting `http://192.168.25.128:8080` shows **"Docker Volume Lab"** — the exact custom content written to the *old*, now-deleted `my-nginx` container — successfully served by the *brand-new* `nginx-volume` container. This is the conclusive proof that Docker named volumes decouple your data's lifetime from any single container's lifetime.*

---

## 🌐 Data Flow — Why Volumes Work (Container Recreation)

```
STEP 1: Write data                     STEP 2: Remove container
┌─────────────────┐                    ┌─────────────────┐
│  my-nginx        │                    │   (deleted)      │
│  container       │   docker rm -f     │                   │
│  ┌─────────────┐ │  ───────────────►  │   container       │
│  │/usr/share/  │ │                    │   layer is gone   │
│  │nginx/html   │◄┼── mounted from ────┤   ...but the      │
│  └──────┬──────┘ │      volume        │   VOLUME is NOT   │
└─────────┼─────────┘                   └────────┬──────────┘
          │                                        │
          ▼                                        ▼
   ┌─────────────────────────────────────────────────────┐
   │           Docker Volume: "html-vol"                  │
   │   (lives on the HOST, outside any container)          │
   │   Content:  <h1>Docker Volume Lab</h1>                │
   └────────────────────────┬──────────────────────────────┘
                             │ mounted again
                             ▼
                ┌─────────────────┐
                │  nginx-volume     │   STEP 3: New container,
                │  (new container)  │   same volume attached
                │  ┌─────────────┐  │   → same data appears!
                │  │/usr/share/  │  │
                │  │nginx/html   │◄─┘
                │  └─────────────┘
                └─────────────────┘
```

---

## 📚 Key Docker Concepts Explained

| Concept | What it is | Why it matters here |
|---|---|---|
| **Image** | A read-only template (layered filesystem + metadata) used to create containers. | `nginx`, `mysql`, `ubuntu`, `hello-world` are all images pulled from Docker Hub. |
| **Container** | A running (or stopped) *instance* of an image, with its own thin writable layer on top. | Everything written inside a container without a volume is lost when the container is removed. |
| **`docker run` vs `docker exec`** | `run` creates a brand-new container from an image; `exec` runs an extra process inside an *already-running* container. | Used constantly throughout the lab to debug/interact with live containers. |
| **`-it` flags** | `-i` keeps STDIN open, `-t` allocates a pseudo-terminal. | Needed for any container you want to interact with via a live shell (`bash`). |
| **`-d` flag** | Runs the container in **detached** mode (in the background), printing only the container ID. | Used for long-running services like `nginx` and `mysql` that shouldn't tie up the terminal. |
| **`-p host:container`** | Publishes a container's internal port onto a host port. | `-p 8080:80` is what makes Nginx reachable from a browser outside Docker's network. |
| **`-e KEY=VALUE`** | Injects an environment variable into the container at startup. | Used to set `MYSQL_ROOT_PASSWORD` without touching any file inside the MySQL image. |
| **`docker cp`** | Copies files between the host and a container's filesystem directly. | Used to quickly swap Nginx's `index.html` without rebuilding anything. |
| **`docker commit`** | Snapshots a running container's current filesystem into a brand-new image. | Used to save the customized Nginx page as `mynginx-custom:latest`. |
| **Docker Volume** | Storage managed by Docker, living independently of any single container's lifecycle. | The actual fix for data loss — the entire focus of Problem 5. |
| **`docker container prune`** | Bulk-removes *all* stopped containers at once. | Faster cleanup than calling `docker rm` on each one individually. |
| **`docker0` bridge network** | Docker's default virtual network interface on the host (commonly `172.17.0.1/16`). | Seen in every `ip a` output — this is how containers get outbound network access by default. |

---

## ✅ Best Practices Applied / Recommended

- Always name your containers explicitly with `--name` — relying on Docker's randomly generated names (like `agitated_sammet`) makes scripts and cleanup harder to manage.
- Use `-d` (detached mode) for any long-running service container (web servers, databases) — reserve `-it` for containers you genuinely need to interact with interactively.
- Prefer **named volumes** (`myvolume`, `html-vol`) over anonymous volumes — named volumes are easy to list (`docker volume ls`), inspect, and reuse across container recreations; anonymous volumes are much harder to track down later.
- Separate **content** and **configuration** into different volumes (as done with `html-vol` and `conf-vol`) when they have different update lifecycles.
- Use a proper `Dockerfile` instead of `docker commit` for anything beyond quick prototyping — `docker commit` snapshots are not reproducible or version-controllable the way a `Dockerfile` is.
- Never store real secrets (like `MYSQL_ROOT_PASSWORD`) in plain `-e` flags in production — use Docker secrets, environment files with restricted permissions, or a secrets manager instead.

---

## ⚠️ Common Mistakes to Avoid

- Multi-line shell commands broken by a misplaced `\` — as seen in Problem 3, a stray space or wrong line-continuation formatting silently mangles the whole `docker run` command into `invalid reference format`.
- Forgetting that `docker rm` requires the container to already be **stopped** (or using `-f` to force it) — trying to remove a running container without `-f` will fail.
- Assuming data written inside a container (without a volume) will survive `docker rm` — it will not; this is exactly the mistake Problem 5 is built to expose and correct.
- Reusing a container **name** that's still taken by a stopped-but-not-removed container — leads to the `"Conflict. The container name ... is already in use"` error seen in Problem 5.
- Confusing `docker run` (always creates something new) with `docker start` (resumes an existing, stopped container) — using the wrong one either creates unwanted duplicate containers or fails outright.

---

## 🧹 Cleanup

To remove everything created across all 5 problems:

```bash
# Stop and remove all containers from this lab
docker rm -f mynginx mynginx2 my-nginx nginx-volume app-database myubuntu 2>/dev/null

# Remove any leftover stopped containers in bulk
docker container prune -f

# Remove the custom image
docker rmi mynginx-custom

# Remove the named volumes
docker volume rm myvolume html-vol conf-vol

# Remove pulled images (optional, frees disk space)
docker rmi nginx mysql ubuntu hello-world
```

---

## 🏁 Summary

| Component | Purpose | Best Practice |
|---|---|---|
| `hello-world` | Confirms Docker is installed and working | Good first sanity check on any new Docker host |
| `ubuntu` (interactive) | Explore a full Linux filesystem inside a container | Use `-it` only for hands-on debugging, not services |
| `mysql` + `-e` | Configure a database container without editing files | Never hardcode real secrets this way in production |
| `nginx` + `-p` + `docker cp` | Serve custom web content, quick file swaps | Use `docker commit` sparingly — prefer Dockerfiles |
| Docker Volumes (`-v`) | Decouple data lifetime from container lifetime | Always use named volumes for anything you can't afford to lose |

---

**Lab result:** Progressed from running a single throwaway `hello-world` container to building and customizing full web/database containers, and finally proved — hands-on — that container data is ephemeral by default, and that Docker named volumes (`myvolume`, `html-vol`, `conf-vol`) are the correct fix: data written to a volume survives full container removal and recreation, verified end-to-end through the browser at each stage.