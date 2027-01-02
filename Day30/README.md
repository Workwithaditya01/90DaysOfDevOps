# Day 30 – Docker Images, Image Layers & Container Lifecycle

![Docker](https://img.shields.io/badge/Technology-Docker-2496ED?logo=docker&logoColor=white)
![Learning](https://img.shields.io/badge/Level-Beginner-brightgreen)
![90DaysOfDevOps](https://img.shields.io/badge/Challenge-90DaysOfDevOps-blue)

This folder contains the Day 30 practical work from the **#90DaysOfDevOps** learning challenge. The exercises focus on Docker images, image layers, container lifecycle management, running-container troubleshooting, and Docker cleanup.

The main learning notes explain each command in beginner-friendly language, including its purpose, options, expected behaviour, and practical usage.

## Learning Objectives

By completing this lesson, you should be able to:

- Download Docker images from Docker Hub.
- List, inspect, review the history of, and remove local images.
- Understand Docker image layers and layer caching.
- Create and manage containers through their lifecycle.
- Run containers in detached mode and publish container ports.
- View and follow container logs.
- Execute commands inside running containers.
- Inspect container configuration and network information.
- Check Docker disk usage and safely clean up unused resources.

## Topics Covered

### 1. Working with Docker Images

Commands covered:

```bash
docker pull nginx
docker pull ubuntu
docker pull alpine
docker images
docker image inspect nginx
docker rmi ubuntu
```

You will learn how to download images, list local images, inspect image metadata, and remove an image.

### 2. Understanding Docker Image Layers

Command covered:

```bash
docker image history nginx
```

This section explains:

- What image layers are.
- How Dockerfile instructions contribute to image layers.
- How image layers can be reused.
- How build caching helps speed up image builds.
- Why some image history entries show `0B`.

### 3. Container Lifecycle

Commands covered:

```bash
docker create --name lifecycle-demo nginx
docker ps -a
docker start lifecycle-demo
docker pause lifecycle-demo
docker unpause lifecycle-demo
docker stop lifecycle-demo
docker restart lifecycle-demo
docker kill lifecycle-demo
docker rm lifecycle-demo
```

You will practise creating, starting, pausing, resuming, stopping, restarting, killing, and removing a container.

### 4. Working with Running Containers

Commands covered:

```bash
docker run -d --name nginx-demo -p 8080:80 nginx
docker logs nginx-demo
docker logs -f nginx-demo
docker exec -it nginx-demo sh
docker exec nginx-demo ls
docker inspect nginx-demo
```

This section covers detached mode, port mapping, logs, interactive shell access, command execution, and container inspection.

After starting the Nginx container, open the following URL in your browser:

```text
http://localhost:8080
```

If the container is running and the port is available, the default Nginx welcome page should appear.

### 5. Docker Cleanup

Commands covered:

```bash
docker stop $(docker ps -q)
docker container prune
docker image prune
docker image prune -a
docker system df
docker system prune
```

You will learn how to stop running containers, remove stopped containers, clean up unused images, and inspect Docker disk usage.

> **Warning:** Cleanup commands can affect resources used by other projects in the current Docker context. Review what will be removed before confirming a prune operation. Do not prune volumes unless you intentionally want to remove eligible unused volume data.

## Prerequisites

Before starting the practical exercises, make sure you have:

- Docker Desktop installed on Windows/macOS, or Docker Engine installed on Linux.
- Docker Engine running.
- A terminal such as Git Bash, PowerShell, Windows Terminal, or a Linux terminal.
- An internet connection for pulling images from Docker Hub.

Verify your Docker installation:

```bash
docker --version
docker info
```

`docker --version` prints the Docker CLI version. `docker info` checks communication with the Docker daemon and displays Docker environment information.

## How to Practise

Follow the exercises in this order:

1. Pull the Nginx, Ubuntu, and Alpine images.
2. List and inspect the downloaded images.
3. Review the Nginx image history.
4. Create the `lifecycle-demo` container and practise its lifecycle commands.
5. Run the `nginx-demo` container with host port `8080` mapped to container port `80`.
6. Open `http://localhost:8080` in your browser.
7. Practise viewing logs, following logs, executing commands, and inspecting the container.
8. Review Docker disk usage before performing cleanup.

Run the commands one at a time and observe the output after each step. Some commands depend on earlier steps. For example, `docker start lifecycle-demo` requires the container to have been created first.

## Important Command Notes

A few commands are worth paying special attention to:

### Correct Nginx run command

```bash
docker run -d --name nginx-demo -p 8080:80 nginx
```

The `--name` option must be followed by the container name. The final `nginx` argument identifies the image.

### Open a shell inside the Nginx container

```bash
docker exec -it nginx-demo sh
```

This opens an interactive shell if `sh` is available in the container. Use `exit` to leave the shell without stopping the container.

### Stop only the practice container

```bash
docker stop nginx-demo
```

The following command stops **all running containers** in the current Docker context, not only the containers created for this lesson:

```bash
docker stop $(docker ps -q)
```

### Container and image cleanup are different

```bash
docker rm CONTAINER_NAME
docker rmi IMAGE_NAME
```

- `docker rm` removes a container.
- `docker rmi` removes a local image.

### Prune commands

```bash
docker container prune
docker image prune
docker image prune -a
docker system prune
```

- `docker container prune` removes stopped containers.
- `docker image prune` removes dangling images by default.
- `docker image prune -a` removes images not used by existing containers.
- `docker system prune` removes several categories of unused Docker data.

`docker container prune -a` is not a valid command option.

## Files in This Lesson

| File | Description |
|---|---|
| `day-30-images-explained.md` | Detailed Day 30 notes with command-by-command explanations, examples, diagrams, screenshot references, and corrections. |
| `README.md` | Overview of the lesson, learning objectives, prerequisites, practice order, and important command notes. |

## Key Learnings

After completing Day 30, you should understand that:

- A Docker image is a template used to create containers.
- A container is an instance created from an image.
- Docker images are assembled from reusable layers.
- Containers have lifecycle states such as Created, Running, Paused, and Exited.
- `docker logs`, `docker exec`, and `docker inspect` are useful troubleshooting tools.
- Port mapping makes a container service accessible through a host port.
- Cleanup commands should be used carefully to avoid removing resources needed by other projects.

---

## Learning Progress

- [ ] Pull and inspect Docker images.
- [ ] Understand Docker image layers and image history.
- [ ] Practise container lifecycle commands.
- [ ] Run Nginx with port mapping.
- [ ] View logs and execute commands inside a container.
- [ ] Inspect container configuration.
- [ ] Review Docker disk usage and practise safe cleanup.

---

**Part of:** [#90DaysOfDevOps](https://github.com/Workwithaditya01/90DaysOfDevOps)

**Day:** 30  
**Topic:** Docker Images & Container Lifecycle
