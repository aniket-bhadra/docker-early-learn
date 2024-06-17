# 🐳 Docker Early Learn

My first-pass Docker notes: the basics I learned when I started.

> This is the **early-learn** repo (fundamentals + beginner notes).
> The structured prep documentation (with full table of contents) lives in my main `docker` repo.

---

## Table of Contents

1. [Problem & Why Containers](#1-problem--why-containers)
2. [Image vs Container](#2-image-vs-container)
3. [First Command](#3-first-command)
4. [Basic Commands](#4-basic-commands)
5. [run vs exec vs start vs stop](#5-run-vs-exec-vs-start-vs-stop)
6. [Port Mapping](#6-port-mapping)
7. [Environment Variables](#7-environment-variables)
8. [Dockerize a Web Application (Dockerfile)](#8-dockerize-a-web-application-dockerfile)
9. [Publishing to Docker Hub](#9-publishing-to-docker-hub)
10. [Docker Compose](#10-docker-compose)
11. [Docker Networking](#11-docker-networking)
12. [Volumes (Data Persistence)](#12-volumes-data-persistence)
13. [Quick Cheat Sheet](#13-quick-cheat-sheet)

---

## 1. Problem & Why Containers

When we build an app in a specific environment, making it work the same on every machine/OS is painful. Different OS, package versions, dependencies, even CLI tools behaving differently, all cause issues. It gets worse when multiple team members need to run the same app, because everyone has to set up the same environment again and again.

**Solution: containers.** Package the app with all its dependencies (including the OS userland) into a container and share it with the team. No repeated setup.

- Containers are lightweight: build, destroy, share, deploy easily.
- Each container runs independently with its own filesystem, tooling and configuration.
- **Docker daemon** is the background service that does the actual work (creating containers, pulling images, etc.).
- **Docker Desktop** gives a GUI to manage and visualize containers and images.

> ⚠️ Correction: a container has its own OS _userland_ (files, tools, libraries) but **shares the host's kernel**. That's why it's lighter than a VM, which runs a full separate OS.

---

## 2. Image vs Container

### What is an image?

A lightweight, standalone, executable package that has everything needed to run software: code, runtime, libraries, environment variables and config files. It's **static** (read-only template).

### What is a container?

A running instance of an image. Think of it as a mini-computer inside your computer: isolated from the rest of the system, with its own tools, code, libraries and config. You can start it, stop it, move it or delete it without affecting anything else.

It's **portable**: run it on any machine that has Docker, regardless of the underlying OS. The app behaves the same everywhere, which makes develop → test → deploy consistent.

### Image vs Container

- Run an image → it becomes a container. A container is a **runtime instance** of an image. No image, no container.
- Image = **recipe**, container = **dish** made from that recipe. Share the recipe (image) and anyone can cook the dish (container) in their own kitchen (system).
- Container = running entity (interact, stop, start, move, delete). Image = static file used to create containers.
- **Sharing a Docker environment = sharing the image.**

---

## 3. First Command

```bash
docker run -it ubuntu
```

- `-it` → interactive mode (`-i` keeps stdin open, `-t` gives a terminal)
- `ubuntu` → image name

Meaning: run a container which has the Ubuntu OS. Now the terminal shows:

```
root@11fd0295a057:/#
```

This means we're **inside the container**. Whatever command I run now executes inside that container.

- `11fd0295a057` → container ID
- `Ctrl + D` → exit the container

---

## 4. Basic Commands

> Run these in the terminal of **your PC**, not inside a container's root terminal.

```bash
docker container ls          # show running containers
docker container ls -a       # show all containers, including stopped ones
docker images                # show images
docker start <container>     # start a stopped container
docker stop <container>      # stop a running container
```

### Run a command inside a container (and come back to local terminal)

```bash
docker exec determined_villani ls
#           (container name)   (command)
```

### Attach the terminal to the container (stay inside)

Use `-it`:

```bash
docker exec -it determined_villani bash
# or
docker exec -it determined_villani sh     # if the container runs busybox (no bash)
```

Now run commands like `ls` directly inside.

### Give a container a name

```bash
docker run -it --name my_container <image_name>
```

### Detached + auto-remove

```bash
docker run -itd --name spiderman --rm busybox
```

Runs a container named `spiderman` from the `busybox` image in **detached mode**.
`--rm` → as soon as the container stops, it's removed automatically.

---

## 5. run vs exec vs start vs stop

| Command | Use it when                                                   |
| ------- | ------------------------------------------------------------- |
| `run`   | you need to **start a new container** from an image           |
| `exec`  | you want to **run a command in an already running container** |
| `start` | you want to **start an existing, stopped container**          |
| `stop`  | you want to **stop a running container**                      |

Flags:

- `-it` → **interactive terminal**: attaches your local terminal to the container's terminal so you can interact directly. Used with both `run` and `exec`.
- `-d` → **detached mode**: container runs in the background and you get your local terminal back immediately. Used with `run`.

---

## 6. Port Mapping

Maps a port inside the container to a port on my local machine (basically exposes the container's port).

```bash
docker run -it -p 1025:1025 <image_name>
#                 local:container
#                 machine port : container port
```

Format is always `-p <host_port>:<container_port>`.

---

## 7. Environment Variables

To pass extra data into a container use `-e`:

```bash
docker run -it -p 1025:1025 -e key=value -e key=value <image_name>
```

---

## 8. Dockerize a Web Application (Dockerfile)

Steps in the `Dockerfile`:

1. Select a **base image** (ubuntu, node, any image).
2. Copy files: **source first, then destination**.
3. Define what runs when someone runs this image.

```dockerfile
FROM node:20-alpine

COPY main.js main.js

ENTRYPOINT [ "node", "main.js" ]
```

- `FROM` → base image
- `COPY <source> <destination>` → source (on my machine) first, destination (inside image) second
- `ENTRYPOINT` → the command that runs when the container starts

Then build the image (in the **same folder as the Dockerfile**):

```bash
docker build -t <image_name> <Dockerfile_path>
docker build -t basic-nodejs .
```

The build process runs every instruction in the Dockerfile and the final result becomes an image.

---

## 9. Publishing to Docker Hub

1. Create a repo on Docker Hub.
2. Name the image the same as the repo (`<username>/<repo>`).
3. Push it.

```bash
docker login
docker tag basic-nodejs <username>/<repo>      # if the image name doesn't match the repo
docker push <username>/<repo>
```

---

## 10. Docker Compose

**Problem:** if I need multiple containers from different images, I have to run `docker run -it -p 1025:1025 -e key=value ... image_name` again and again. Tedious. And in a team everyone has to know how many containers to run and ask for env variables, ports and other config each time.

**Solution:** Docker Compose. Used when we need to run **multiple containers**. All config goes in a `docker-compose.yml` file.

```yaml
services:
  db: # any service name I want
    image: postgres # comes from hub.docker.com
    ports:
      - "5432:5432" # port mapping
    environment: # env variables
      POSTGRES_USER: postgres
      POSTGRES_DB: review
      POSTGRES_PASSWORD: password

  cache: # one more service
    image: redis
    ports:
      - "6379:6379"
```

> The top-level `version: '3.8'` key is obsolete in newer Docker Compose and can be skipped (it just gives a warning).

Run these in the **same folder as the compose file**:

```bash
docker compose up         # pull configured images and run all containers
docker compose up -d      # same, but in the background (terminal comes back)
docker compose down       # remove the stack of containers (and its networks)
```

`docker compose down` removes the containers, but the **images stay** on my machine.

---

## 11. Docker Networking

### What is a NIC?

The **Network Interface Card (NIC)** is the physical device that connects your PC to the router, and hence to the internet. (Plug an Ethernet cable into your PC and you're plugging into the NIC.)

- Its main job is to give a **physical connection** to the network.
- It translates data from the computer into a format that can travel over the network.
- It translates incoming data into a format the computer understands.

So the NIC does the heavy lifting of sending/receiving data. Without it, no network or internet.

### How a container reaches the internet (default bridge)

1. Container sends data via its **virtual NIC**.
2. Data goes to the **Docker bridge**.
3. Bridge forwards it to the **physical NIC** of my PC.
4. Physical NIC sends it to the **router**, which sends it to the internet.

### Virtual NIC vs Bridge

- **Virtual NIC** = software emulation of a network card. Each container has its own, used to send/receive data.
- **Bridge** = a virtual network that connects those virtual NICs together. It acts like a **switch**, forwarding data between containers, the host machine, or the physical NIC for the internet.

They're closely related (the virtual NIC connects _to_ the bridge) but not the same thing.

### Isolation

- The bridge network (container network) and the host PC network are **different and isolated** from each other for security and management.
- A container can't talk directly to the host PC unless explicitly configured.

### Useful commands

```bash
docker network ls                  # list networking drivers/networks available locally
docker network inspect bridge      # see which containers are connected to the bridge
```

Between the host machine and Docker, a **bridge** is established. All containers are connected to this bridge network **by default**, and through it they can reach the internet. So the default driver is `bridge`.

---

### Network drivers

#### 1. Bridge (default)

Needs **port mapping** (`-p`) to reach container ports from the host.

#### 2. Host

```bash
docker run -it --network=host busybox
```

The container is connected **directly to the host's network**. It shares the host's network namespace, so it uses the same network interfaces, **same IP address, same set of ports, same routing table** as the host.

Data flow to the internet:

1. Container sends data to its network namespace (which is the same as the host's).
2. Goes to the host PC's network stack, connected to the physical NIC.
3. Physical NIC sends it to the router.
4. Router sends it to the internet.

So host mode **bypasses the virtual NIC and Docker bridge**. This can improve network performance, but the container is **less isolated** from the host, which may matter for security.

> Note: host mode works fully on Linux. On Docker Desktop (Windows/Mac) it has limitations, depending on version/settings.

#### 3. None

```bash
docker run -it --network=none busybox
```

The container has **no network/internet connection**.

#### Bridge vs Host (main difference)

- **Bridge** → need port mapping, need to expose ports.
- **Host** → no need to expose ports. The app's running port is automatically available on the host, because host and container are on the same network.

---

### What is a network namespace?

A Linux kernel feature that gives **isolation for network resources**: interfaces, IP addresses, routing tables, firewall rules. Creating one = creating a separate instance of the network stack.

Analogy: separate **rooms** (namespaces) in a **house** (host machine). Each room has its own network devices and rules, isolated from the others.

Namespaces are used in **all** Docker network modes, not only host mode:

- **Default bridge / user-defined bridge:** Docker creates a new, isolated network namespace for every container (own devices, IPs, routing tables).
- **Host mode:** the container shares the host's network namespace.

### Virtual NIC vs Network Namespace

- **Network namespace** = isolated workspace for network resources (interfaces, routing tables, firewall rules).
- **Virtual NIC** = software version of a physical NIC; the device that lets a container connect to a network.

When a container is created, Docker creates a new network namespace for it **and** a virtual NIC inside that namespace. That virtual NIC is what lets it send/receive traffic. They work together but aren't the same thing.

### Important

- Each container has **its own network namespace**, regardless of which network it's connected to. Even if multiple containers are on the same network, they **don't share** a namespace. They can still talk to each other, but their resources stay isolated.
- **Exception:** in host mode, the container shares the namespace with the host.

### Summary: how traffic reaches the internet

- **Default / user-defined bridge:** container → its network namespace → its virtual NIC → Docker bridge → host PC's network stack → physical NIC → router → internet.
- **Host mode:** container → network namespace (same as host's) → host PC's network stack → physical NIC → router → internet.

---

### Custom (user-defined) bridge network

Create one:

```bash
docker network create milkyway
#                     (network name)
```

How it works:

1. **Create user-defined bridge:** Docker sets up a new network that containers can join, just like the default bridge.
2. **Create container:** Docker creates a virtual NIC for it, same as on the default bridge.
3. **Connect:** use `--network=milkyway` when running the container, and Docker connects its virtual NIC to the `milkyway` bridge instead of the default one.
4. **Functionality:** the container can talk to other containers on `milkyway` and reach the internet through the bridge.

```bash
docker run -itd --name thor --network=milkyway busybox
```

Remove it:

```bash
docker network rm milkyway
```

### User-defined bridge vs default bridge

- ✅ **Automatic DNS resolution** between containers (containers can reach each other by name).
- ✅ **Better isolation.** Containers without `--network` all land on the default bridge, so unrelated stacks/services can talk to each other (a risk). A user-defined network is a scoped network: only containers attached to it can communicate.
- ✅ **Configurable per network.** Each user-defined network has its own configurable bridge. The default bridge can be configured too, but all containers share the same settings. Different app groups with different network needs can each get their own settings.
- ✅ **Attach/detach on the fly** without stopping or restarting containers. On the default bridge, you'd have to stop the container and recreate it with different network options.

That's why user-defined networks are usually preferred over the default bridge.

### One container, multiple networks

A container can be connected to **multiple networks**.

```bash
docker network connect milkyway thor        # connect thor to milkyway
docker network disconnect milkyway thor     # disconnect thor from milkyway
```

---

## 12. Volumes (Data Persistence)

When we create a container it gets its own filesystem, but when we **destroy** the container that data is destroyed too. Everything I did inside is lost.

To prevent this we use **Docker volumes**. A container is isolated from the host, but we can **mount a directory** from the host inside the container. Then the container has access to that directory, and the data stays on the host even after the container is deleted.

### Host volume (bind mount)

```bash
docker run -it -v "D:\temporary files\doc folder:/home/abc" ubuntu
#                  host machine location : mounted location inside container
```

- `-v` → volume mounting
- Anything I do inside `/home/abc` in the container is saved in the host folder and stays after the container is deleted.

### Two types

1. **Host volumes** (official name: _bind mounts_) → I choose the exact host path.
2. **Named volumes** → Docker manages the location.

Both store data on the host machine. The difference is **who manages the location**:

- **Host volume:** I specify the exact path on the host.
- **Named volume:** Docker decides where it lives (usually `/var/lib/docker/volumes/` on Linux). I don't care about host filesystem details and just focus on the app.

### Named volume commands

```bash
docker volume create my_volume
docker run -it -v my_volume:/path/in/container ubuntu

docker volume ls                       # list volumes
docker volume inspect my_volume        # inspect a volume
docker volume rm my_volume             # remove a volume
```

- Data in a named volume **persists** even after the container is deleted. Docker doesn't auto-delete volumes when removing a container.
- To reuse the data in a new container, use the same volume name:
  `docker run -it -v my_volume:/path/in/container ubuntu`

### Which one to use?

Named volumes have better benefits: easier to back up/migrate, safer updates/upgrades, better performance.

- **Named volumes** → all data that needs to persist (databases, unique data).
- **Host volumes** → sharing config and other files between the Docker host and the container.

---

## 13. Quick Cheat Sheet

| What                                | Command                                                        |
| ----------------------------------- | -------------------------------------------------------------- |
| Run a container interactively       | `docker run -it <image>`                                       |
| Run detached with name, auto-remove | `docker run -itd --name <name> --rm <image>`                   |
| List running containers             | `docker container ls`                                          |
| List all containers                 | `docker container ls -a`                                       |
| List images                         | `docker images`                                                |
| Start / stop container              | `docker start <c>` / `docker stop <c>`                         |
| Run command in running container    | `docker exec <c> <cmd>`                                        |
| Open shell in running container     | `docker exec -it <c> bash` (or `sh`)                           |
| Port mapping                        | `docker run -p <host>:<container> <image>`                     |
| Env variables                       | `docker run -e key=value <image>`                              |
| Build image                         | `docker build -t <name> .`                                     |
| Push image                          | `docker push <username>/<repo>`                                |
| Compose up / background / down      | `docker compose up` / `up -d` / `down`                         |
| List networks                       | `docker network ls`                                            |
| Inspect bridge                      | `docker network inspect bridge`                                |
| Create / remove network             | `docker network create <n>` / `docker network rm <n>`          |
| Connect / disconnect container      | `docker network connect <n> <c>` / `disconnect`                |
| Host / none network                 | `docker run --network=host <image>` / `--network=none <image>` |
| Host volume (bind mount)            | `docker run -v "<host_path>:<container_path>" <image>`         |
| Named volume                        | `docker run -v <vol>:<container_path> <image>`                 |
| Volume commands                     | `docker volume create / ls / inspect / rm`                     |
