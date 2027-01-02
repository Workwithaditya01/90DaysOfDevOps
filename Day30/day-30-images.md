# Day 30 – Docker Images, Image Layers & Container Lifecycle

> **Learning goal:** Understand what each Docker command does, why it is used, what output or behaviour to expect, and how the commands fit into a real container workflow.

---

## Table of Contents

1. [Before You Start](#before-you-start)
2. [Task 1 – Working with Docker Images](#task-1--working-with-docker-images)
3. [Task 2 – Understanding Image Layers](#task-2--understanding-image-layers)
4. [Task 3 – Container Lifecycle](#task-3--container-lifecycle)
5. [Task 4 – Working with Running Containers](#task-4--working-with-running-containers)
6. [Task 5 – Docker Cleanup](#task-5--docker-cleanup)
7. [Quick Command Reference](#quick-command-reference)
8. [Key Learnings](#key-learnings)

---

## Before You Start

Make sure Docker Desktop (Windows/macOS) or Docker Engine (Linux) is installed and running.

You can verify the Docker CLI installation with:

```bash
docker --version
```

- `docker` is the Docker command-line client.
- `--version` prints the installed Docker CLI version.
- This confirms that the command is available; it does **not** by itself prove that the Docker daemon is running.

To check whether the Docker daemon is reachable, run:

```bash
docker info
```

If Docker is running, this displays details about the client, server, storage driver, images, containers, and other settings. If the daemon is unavailable, Docker reports a connection error.

---

# Task 1 – Working with Docker Images

## 1. Pull images from Docker Hub

```bash
docker pull nginx
docker pull ubuntu
docker pull alpine
```

### What does `docker pull` do?

`docker pull` downloads a Docker image from a registry (Docker Hub is the default registry when no other registry is specified) to your local machine.

### Break down each command

| Command | Explanation |
|---|---|
| `docker pull nginx` | Downloads the Nginx image. |
| `docker pull ubuntu` | Downloads the Ubuntu Linux image. |
| `docker pull alpine` | Downloads the Alpine Linux image. |

When no tag is provided, Docker uses the `latest` tag by default. For clarity and repeatability, real projects should normally specify an intentional version, for example:

```bash
docker pull nginx:1.27
```

Here, `nginx` is the image name and `1.27` is the tag.

### What happens behind the scenes?

1. Docker checks whether the requested image layers are already available locally.
2. It contacts the registry if layers are missing.
3. It downloads the missing layers.
4. It stores the image locally so you can create containers from it.

### Why pull these three images?

- **Nginx:** A web server and reverse proxy, commonly used to serve websites and route requests.
- **Ubuntu:** A general-purpose Linux distribution with a broad package ecosystem.
- **Alpine:** A minimal Linux distribution often used as a small base image.

### Screenshot

![Pull Images](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/d70e42d9fbfe63634f6d4d0a71ec42dc3ea4db61/images/Day%2030/Day%2030%201.png)

---

## 2. List all locally available images

```bash
docker images
```

### What does this command do?

It lists Docker images currently stored on your local machine. It does not list every image available on Docker Hub.

The output normally includes:

| Column | Meaning |
|---|---|
| `REPOSITORY` | Image name, such as `nginx` or `ubuntu`. |
| `TAG` | Image version/tag, such as `latest`. |
| `IMAGE ID` | Short identifier for the image. |
| `CREATED` | When the image was created. |
| `SIZE` | Reported image size. |

### Useful variation

```bash
docker image ls
```

This is the newer, equivalent form of `docker images`.

### Screenshot

![All images](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/d70e42d9fbfe63634f6d4d0a71ec42dc3ea4db61/images/Day%2030/day%2030%202.png)

---

## 3. Ubuntu vs Alpine

Both Ubuntu and Alpine can be used as base images, but they have different goals.

### Ubuntu

- General-purpose Linux distribution.
- Provides a broad set of packages and familiar tools.
- Usually larger than a minimal Alpine image.
- Can be convenient when an application needs packages or libraries commonly available in Ubuntu.

### Alpine

- Minimal Linux distribution.
- Usually has a smaller base image.
- Can reduce image download and storage size.
- Uses **musl libc** and BusyBox in its standard environment, rather than the glibc and GNU toolset commonly found in Ubuntu. Some applications or dependencies may therefore need extra compatibility checks.

### Important practical lesson

A smaller image is not automatically the best image. Choose a base image that is compatible with your application, maintained, secure, and suitable for your operational needs.

---

## 4. Inspect an image

```bash
docker image inspect nginx
```

### What does this command do?

It displays detailed metadata about the local `nginx` image in JSON format.

The command is useful when you need to investigate how an image is configured before creating a container from it.

### Important information in the output

| Field / information | What it tells you |
|---|---|
| Image ID | Unique identifier for the image. |
| RepoTags | Names and tags associated with the image. |
| Created | Image creation timestamp. |
| Os | Operating system the image targets. |
| Architecture | Target CPU architecture, such as `amd64` or `arm64`. |
| Config.Env | Environment variables configured in the image. |
| Config.Entrypoint | Executable configured as the container entrypoint. |
| Config.Cmd | Default command or arguments. |
| RootFS.Layers | Identifiers for the image's filesystem layers. |
| Config.WorkingDir | Default working directory configured in the image. |

### Why is image inspection useful?

Suppose a container starts with an unexpected command or uses an unexpected environment variable. Inspecting the image can help you understand its default configuration.

> **Remember:** `docker image inspect` inspects an image. `docker inspect` can inspect a container or other Docker objects, depending on the object supplied.

### Screenshot

![Inspect nginx](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/d70e42d9fbfe63634f6d4d0a71ec42dc3ea4db61/images/Day%2030/day%2030%202.png)

---

## 5. Remove an image

```bash
docker rmi ubuntu
```

### What does `docker rmi` do?

`docker rmi` removes a locally stored image. `rmi` means **remove image**.

In this example, Docker tries to remove the local image named `ubuntu`.

### Important points

- Removing an image does not remove the image from Docker Hub.
- Docker may refuse to remove an image if an existing container references it.
- If an image has multiple tags, removing one tag may only remove that tag reference rather than all underlying image data.
- You can use an image ID instead of its repository name.

Example:

```bash
docker rmi IMAGE_ID
```

Replace `IMAGE_ID` with the actual ID shown by `docker images`.

### Screenshot

![Remove images](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/d70e42d9fbfe63634f6d4d0a71ec42dc3ea4db61/images/Day%2030/day%2030%204.png)

---

# Task 2 – Understanding Docker Image Layers

## 1. View image history

```bash
docker image history nginx
```

### What does this command do?

It displays the history of the image: the build instructions or changes that contributed to the image's layers.

The output commonly includes:

| Column | Meaning |
|---|---|
| `IMAGE` | Image or layer identifier. |
| `CREATED` | When the layer was created. |
| `CREATED BY` | Command or instruction associated with the layer. |
| `SIZE` | Size attributed to that layer. |
| `COMMENT` | Optional comment. |

### Why is image history useful?

- Helps you understand how an image was assembled.
- Helps investigate unexpectedly large images.
- Shows the commands or build steps recorded in image history.
- Helps you learn how a Dockerfile contributes to the final image.

### Screenshot

![Image history](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59eb4d0b88f4adee67d0070a2091b02ed32282ed/images/Day%2030/day%2050%205.png)

## 2. What are Docker image layers?

A Docker image is assembled from layers. Filesystem-changing build instructions such as `RUN`, `COPY`, and `ADD` normally create filesystem layers.

For example:

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
RUN apt-get update
```

- `FROM nginx` starts the build from the Nginx base image.
- `COPY` adds a file to the image and creates a filesystem layer.
- `RUN` executes a command during the build and records its filesystem changes in a layer.

The layers are read-only when used as part of an image. When Docker creates a container, it adds a separate writable container layer above the image layers.

### Simplified layer diagram

```text
              Container
       ┌─────────────────────┐
       │ Writable container  │  ← Runtime changes
       │ layer               │
       ├─────────────────────┤
       │ Image layer: COPY   │  ← Application files
       ├─────────────────────┤
       │ Image layer: RUN    │  ← Installed changes
       ├─────────────────────┤
       │ Base image layers   │  ← FROM nginx
       └─────────────────────┘
```

### Common Dockerfile instructions

| Instruction | Main purpose | Filesystem layer? |
|---|---|---|
| `FROM` | Selects the base image. | Uses the base image's existing layers. |
| `RUN` | Executes a command during image build. | Normally yes, for filesystem changes. |
| `COPY` | Copies files into the image. | Normally yes. |
| `ADD` | Copies files and supports additional source handling. | Normally yes. |
| `ENV` | Sets image environment variables. | Configuration/metadata change; not a filesystem layer by itself. |

Other instructions such as `CMD`, `ENTRYPOINT`, `EXPOSE`, `LABEL`, and `WORKDIR` can change image configuration or metadata without adding filesystem data.

## 3. Why does Docker use layers?

1. **Reuse:** Images can share common base layers.
2. **Smaller downloads:** A registry can send only layers that the client does not already have.
3. **Build caching:** Docker can reuse eligible unchanged build steps.
4. **Storage efficiency:** Shared layers do not need to be stored repeatedly by the same Docker image store.
5. **Versioning:** Image history helps show how an image was assembled.

## 4. Why do some layers show `0B`?

A `0B` entry in `docker image history` often represents an instruction that changed image configuration or metadata but did not add filesystem data.

Examples include:

```dockerfile
ENV APP_ENV=production
CMD ["nginx", "-g", "daemon off;"]
EXPOSE 80
LABEL maintainer="team"
WORKDIR /app
```

These instructions can still be important. `0B` does not mean the instruction had no effect; it means it did not add measurable filesystem content to that history entry.

---

# Task 3 – Understanding the Container Lifecycle

A container moves through different states during its lifetime.

### Simplified lifecycle

```text
       docker create
              │
              ▼
          CREATED
              │
       docker start
              ▼
          RUNNING
          /      \
 docker pause   docker stop
       │            │
       ▼            ▼
    PAUSED        EXITED
       │            │
 docker unpause  docker start
       │            │
       └──► RUNNING ◄┘

RUNNING ── docker kill ──► EXITED
EXITED  ── docker rm   ──► REMOVED
```

The following tasks use a container named `lifecycle-demo`.

## 1. Create a container

```bash
docker create --name lifecycle-demo nginx
```

### Break down the command

- `docker`: Calls the Docker CLI.
- `create`: Creates a container but does not start it.
- `--name lifecycle-demo`: Assigns the container the readable name `lifecycle-demo`.
- `nginx`: Specifies the image used to create the container.

### What happens?

Docker creates the container using the local Nginx image (or reports an error if the required image is not available and cannot be obtained). The container remains in the **Created** state.

This is different from `docker run`, which creates and starts a container.

## 2. List all containers

```bash
docker ps -a
```

### Explanation

- `docker ps` lists running containers by default.
- `-a` means all containers, including stopped and created containers.

Useful comparison:

```bash
docker ps       # Running containers only
docker ps -a    # All containers
```

After the previous `docker create` command, `docker ps -a` should show `lifecycle-demo` with a status similar to `Created`.

### Screenshot

![Created container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/day%2030-6.png)

## 3. Start a container

```bash
docker start lifecycle-demo
```

### Explanation

- `docker start` starts an existing stopped or created container.
- `lifecycle-demo` is the name of the container to start.

The container now enters the **Running** state, assuming its configured process starts successfully.

> `docker start` does not create a new container. It starts the existing one.

### Screenshot

![Start container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/day%2030-7.png)

## 4. Pause a container

```bash
docker pause lifecycle-demo
```

### Explanation

- `docker pause` suspends the processes running inside a container.
- `lifecycle-demo` identifies the target container.

The container becomes **Paused**. Its processes are frozen; the container is not removed and its data is not deliberately deleted.

### When is this useful?

Pausing can be useful for temporarily suspending a container's processes, for example during certain troubleshooting or resource-management tasks.

### Screenshot

![Pause container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/docker%2030-8.png)

## 5. Unpause a container

```bash
docker unpause lifecycle-demo
```

### Explanation

- `docker unpause` resumes processes that were suspended by `docker pause`.
- `lifecycle-demo` is the paused container.

The container returns to the **Running** state.

### Screenshot

![Unpause container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/day%2030-9.png)

## 6. Stop a container

```bash
docker stop lifecycle-demo
```

### Explanation

`docker stop` asks the main process inside the container to stop gracefully. Docker sends a termination signal (normally `SIGTERM`) and waits for a grace period. If the process does not exit in time, Docker sends `SIGKILL`.

The container enters the **Exited** state. It still exists and can be started again.

### Screenshot

![Stop container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/day%2030-10.png)

## 7. Restart a container

```bash
docker restart lifecycle-demo
```

### Explanation

`docker restart` stops and then starts the same container.

This can be useful after changing something outside the container that requires the process to restart, or when you want to restart a service.

The container should return to the **Running** state if its main process starts successfully.

### Screenshot

![Restart container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/day%2030-11.png)

## 8. Kill a container

```bash
docker kill lifecycle-demo
```

### Explanation

`docker kill` sends a signal to the container's main process. By default, it sends `SIGKILL`, which terminates the process immediately rather than giving it the normal graceful shutdown period used by `docker stop`.

The container remains present but enters the **Exited** state.

### `docker stop` vs `docker kill`

| Command | Behaviour |
|---|---|
| `docker stop` | Requests a graceful shutdown first, then force-kills after the timeout if needed. |
| `docker kill` | Sends `SIGKILL` by default for immediate termination. |

Use `docker stop` for normal operations. Use `docker kill` when immediate termination is required.

### Screenshot

![Kill container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/day%2030-12.png)

## 9. Remove a container

```bash
docker rm lifecycle-demo
```

### Explanation

- `docker rm` removes a container.
- `lifecycle-demo` identifies the container to remove.

Normally, a container must be stopped before it can be removed. Since the previous command killed it, it should be in the Exited state.

### Important distinction

- `docker rm` removes a container.
- `docker rmi` removes an image.

Removing a container does not automatically remove the image it was created from.

### Screenshot

![Remove container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/59d006a2fb2cd8b48211e1b202460f31ecc819cc/images/Day%2030/day%2030-13.png)

---

# Task 4 – Working with Running Containers

## 1. Run Nginx in detached mode and publish a port

### Correct command

```bash
docker run -d --name nginx-demo -p 8080:80 nginx
```

> **Correction to the original command:** The original line was `docker run -d --name -p 8080:80 nginx-demo nginx`. It is incorrectly ordered: `--name` requires a name immediately after it. The corrected command above names the container `nginx-demo`, publishes the port, and uses the `nginx` image.

### Break down every part

| Part | Explanation |
|---|---|
| `docker run` | Creates a new container and starts it. |
| `-d` | Runs the container in detached mode (in the background). |
| `--name nginx-demo` | Gives the container the name `nginx-demo`. |
| `-p 8080:80` | Maps host port `8080` to container port `80`. |
| `nginx` | The image used to create the container. |

### Understand port mapping

```text
Your computer                         Nginx container
┌────────────────────┐               ┌────────────────────┐
│ Host port 8080     │ ────────────► │ Container port 80  │
│ http://localhost   │               │ Nginx listens here │
└────────────────────┘               └────────────────────┘
```

Open this address in your browser:

```text
http://localhost:8080
```

You should see the default Nginx welcome page if the container started successfully.

### Screenshot

![Run Nginx container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/a27a28c34f43b3187b73ff190e4beb5e5128b3ca/images/Day%2030/day%2013-13%202.png)

![Nginx in browser](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/a27a28c34f43b3187b73ff190e4beb5e5128b3ca/images/Day%2030/day%2013-14.png)

## 2. View container logs

```bash
docker logs nginx-demo
```

### Explanation

- `docker logs` displays the standard output (`stdout`) and standard error (`stderr`) captured from a container.
- `nginx-demo` is the container name.

Logs help you investigate application startup messages, errors, and other output written by the container's main process.

Note: Not every application writes all its logs to standard output or standard error. Some applications write logs to files inside the container instead.

### Screenshot

![View logs](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/a27a28c34f43b3187b73ff190e4beb5e5128b3ca/images/Day%2030/day%2013-15.png)

## 3. Follow logs continuously

```bash
docker logs -f nginx-demo
```

### Explanation

- `docker logs` displays container logs.
- `-f` means follow: keep the command open and display new log output as it arrives.
- `nginx-demo` is the target container.

This is useful when troubleshooting an application while it is running.

Press `Ctrl+C` to stop following the logs. This exits the log-viewing command; it does **not** stop the container.

### Screenshot

![Follow logs](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/a27a28c34f43b3187b73ff190e4beb5e5128b3ca/images/Day%2030/day%2013-16.png)

## 4. Execute a command inside a running container

### Original command

```bash
docker exec -it nginx-demo nginx
```

### What does `docker exec` do?

`docker exec` runs a new command inside an already running container.

Breakdown:

- `docker exec`: Execute a command in a running container.
- `-i`: Keep standard input open.
- `-t`: Allocate a terminal (TTY).
- `nginx-demo`: The target container.
- `nginx`: The command being executed inside it.

### Important correction

Running `nginx` this way attempts to start another Nginx process inside the container. It is **not** the normal way to open a terminal for troubleshooting, and it may fail because the existing Nginx process is already using the required resources or ports.

For an interactive shell, use:

```bash
docker exec -it nginx-demo sh
```

This opens a shell inside the container if `sh` is available. The prompt changes to indicate that commands are being run inside the container.

For example, inside the container you can run:

```sh
ls
pwd
nginx -v
exit
```

- `ls` lists files and directories.
- `pwd` prints the current directory.
- `nginx -v` prints the Nginx version.
- `exit` leaves the shell without stopping the container.

### Screenshot

![Execute in container](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/a27a28c34f43b3187b73ff190e4beb5e5128b3ca/images/Day%2030/day%2013-17.png)

## 5. Run a single command inside a container

```bash
docker exec nginx-demo ls
```

### Explanation

- `docker exec` runs a command inside an already running container.
- `nginx-demo` is the container name.
- `ls` lists the files and directories in the command's working directory inside the container.

Unlike the previous interactive-shell example, this command runs `ls`, prints its output, and exits. It does not open a persistent shell.

### Screenshot

![Run a single command](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/a27a28c34f43b3187b73ff190e4beb5e5128b3ca/images/Day%2030/day%2013-18.png)

## 6. Inspect a container

```bash
docker inspect nginx-demo
```

### Explanation

`docker inspect` returns detailed low-level information about the specified Docker object. Here, the object is the container named `nginx-demo`.

The output is JSON and can contain many fields. Useful information includes:

| Information | Where to look / what it means |
|---|---|
| Container ID | Unique container identifier. |
| Image | Image ID used to create the container. |
| Network settings | Network mode, networks, and container IP information. |
| Port bindings | Host-to-container port mappings, such as `8080` to `80`. |
| Mounts | Volumes or bind mounts attached to the container. |
| Restart policy | What Docker should do if the container exits. |
| State | Whether the container is running, paused, or exited. |

### Useful filtered command

To print only the container's IP address on its network:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' nginx-demo
```

The `-f` option applies a Go template to the inspect output. The template selects the IP address from the container's network settings.

---

# Task 5 – Docker Cleanup

Cleanup commands can remove containers and images and reclaim disk space. **Read the command carefully before running it**, especially when working on a machine that contains other projects.

## 1. Stop all running containers

```bash
docker stop $(docker ps -q)
```

### Break down the command

- `docker ps -q`: Lists IDs of running containers only. `-q` means quiet output (IDs only).
- `$(...)`: Shell command substitution. It runs the command inside the parentheses and inserts its output into the outer command.
- `docker stop`: Stops the container IDs supplied to it.

In other words, the shell first obtains all running container IDs and then passes them to `docker stop`.

### Important warning

This affects **every running container** managed by the current Docker context, not just the containers from this exercise.

If no containers are running, the substitution is empty and Docker may report that a container argument is required.

To stop only the container created in this exercise, use:

```bash
docker stop nginx-demo
```

## 2. Remove all stopped containers

```bash
docker container prune
```

### Explanation

- `docker container prune` removes all stopped containers.
- Docker asks for confirmation unless you provide `-f` / `--force`.
- Running containers are not removed by this command.

To skip the confirmation prompt:

```bash
docker container prune -f
```

### Correction to the original `-a` command

The original file also listed:

```bash
docker container prune -a
```

`docker container prune` does not support `-a` as an option. The plain command already removes all stopped containers. Use `docker container prune` or `docker container prune -f`.

## 3. Remove unused images

```bash
docker image prune
```

### Explanation

This removes dangling images by default. Dangling images are untagged image layers that are not referenced by a tagged image.

To remove **all images not used by any existing container**, including tagged images, use:

```bash
docker image prune -a
```

### Be careful

- `docker image prune` is narrower.
- `docker image prune -a` is more aggressive.
- Docker asks for confirmation unless `-f` is used.
- An image used by an existing container is not considered unused for this operation.

## 4. Check Docker disk usage

```bash
docker system df
```

### Explanation

This displays how much disk space Docker is using.

The output commonly reports usage for:

- Images
- Containers
- Local volumes
- Build cache

It also shows reclaimable space where applicable.

This command is useful before cleanup because it helps you understand where Docker storage is being used.

### Screenshot

![Docker disk usage](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/d1386ac949205d72860aa2e63587b24a60130753/images/Day%2030/30%20last.png)

## 5. Additional cleanup command: `docker system prune`

The original command list includes `docker system prune`, although the task does not show it as a separate executed step.

```bash
docker system prune
```

This removes unused Docker data, including stopped containers, unused networks, dangling images, and build cache. Docker displays a confirmation prompt before proceeding.

A more aggressive variation is:

```bash
docker system prune -a
```

This also removes unused images that are not referenced by existing containers, not only dangling images.

> **Caution:** Do not run broad prune commands on a shared or important development machine without checking what will be removed. Add `--volumes` only when you deliberately want to prune eligible unused volumes; volume cleanup can permanently delete stored data.

---

# Quick Command Reference

## Image commands

| Command | Purpose |
|---|---|
| `docker pull IMAGE` | Download an image from a registry. |
| `docker images` | List local images. |
| `docker image ls` | List local images (equivalent form). |
| `docker image inspect IMAGE` | Display image metadata. |
| `docker image history IMAGE` | Display image build history. |
| `docker rmi IMAGE` | Remove a local image. |

## Container lifecycle commands

| Command | Purpose |
|---|---|
| `docker create IMAGE` | Create a container without starting it. |
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers. |
| `docker start CONTAINER` | Start an existing container. |
| `docker pause CONTAINER` | Suspend processes in a container. |
| `docker unpause CONTAINER` | Resume paused processes. |
| `docker stop CONTAINER` | Stop a container gracefully, with a timeout. |
| `docker restart CONTAINER` | Restart a container. |
| `docker kill CONTAINER` | Send a signal (SIGKILL by default). |
| `docker rm CONTAINER` | Remove a container. |

## Running-container and troubleshooting commands

| Command | Purpose |
|---|---|
| `docker run -d --name NAME -p HOST:CONTAINER IMAGE` | Create and start a detached container with port mapping. |
| `docker logs CONTAINER` | Display captured container logs. |
| `docker logs -f CONTAINER` | Follow container logs continuously. |
| `docker exec -it CONTAINER sh` | Open an interactive shell if available. |
| `docker exec CONTAINER COMMAND` | Run one command inside a running container. |
| `docker inspect CONTAINER` | Display detailed container information. |

## Cleanup and storage commands

| Command | Purpose |
|---|---|
| `docker stop $(docker ps -q)` | Stop all running containers in the current Docker context. |
| `docker container prune` | Remove all stopped containers. |
| `docker image prune` | Remove dangling images. |
| `docker image prune -a` | Remove images not used by existing containers. |
| `docker system df` | Show Docker disk usage. |
| `docker system prune` | Remove several categories of unused Docker data. |

---

# Key Learnings

- Docker images are templates used to create containers.
- `docker pull` downloads images from a registry.
- `docker images` lists images stored locally.
- `docker image inspect` reveals image configuration and metadata.
- `docker image history` helps explain how an image was assembled.
- Docker images use reusable layers, and containers add a writable layer at runtime.
- Containers move through lifecycle states such as Created, Running, Paused, Exited, and Removed.
- `docker stop` requests a graceful shutdown, whereas `docker kill` sends `SIGKILL` by default.
- `docker logs`, `docker exec`, and `docker inspect` are useful for troubleshooting.
- Port mapping makes a container service accessible through a host port.
- Cleanup commands should be used carefully because they can affect resources belonging to other projects.

---

# Commands Practiced

```bash
# Images
docker pull
docker images
docker image inspect
docker image history
docker rmi

# Container lifecycle
docker create
docker ps
docker ps -a
docker start
docker pause
docker unpause
docker stop
docker restart
docker kill
docker rm

# Running containers
docker run
docker logs
docker logs -f
docker exec
docker inspect

# Cleanup and disk usage
docker container prune
docker image prune
docker system prune
docker system df
```

---

## Notes on corrections made

The following command issues in the original notes have been clarified in this version:

1. **Nginx `docker run`:** Corrected the position of the container name. Use `docker run -d --name nginx-demo -p 8080:80 nginx`.
2. **Interactive `docker exec`:** Explained that `docker exec -it nginx-demo nginx` runs the Nginx executable, not a shell. Use `docker exec -it nginx-demo sh` to open a shell.
3. **`docker container prune -a`:** Removed as an invalid option. `docker container prune` already removes all stopped containers.
4. **Image pruning:** Clarified that `docker image prune` removes dangling images by default; `docker image prune -a` removes all images not used by existing containers.
5. **Image layers:** Clarified that filesystem-changing instructions normally create filesystem layers, while metadata/configuration instructions can appear as `0B` history entries.

