# Docker Lab (TP 3): Containers with Nginx

Hands-on lab report for the **Cloud / Docker** practical work at ISI (Institut Supérieur d'Informatique, Université Tunis El Manar), L3CS, 2026-2027.

The full report with terminal screenshots is here: [`report/TP3_Docker_Report.pdf`](report/TP3_Docker_Report.pdf)

---

## Objectives

- Install Docker on Ubuntu
- Run and manage containers (`run`, `ps`, `inspect`, `exec`, `rm`)
- Serve a web page with an **Nginx** container and customize it
- Persist data with **volumes**
- Pass configuration with **environment variables**

## Environment

| Item | Value |
|---|---|
| OS | Ubuntu 20.04 (focal) in VirtualBox |
| Docker | `docker.io` package from the Ubuntu repositories |
| Image | `nginx:latest` (Docker Hub) |
| Browser test | Firefox on `localhost:8080` / `localhost:8081` |

---

## Core concepts

| Term | Meaning |
|---|---|
| **Image** | Read-only template (e.g. `nginx:latest`) |
| **Container** | A running or stopped instance of an image |
| **Registry** | Server that stores images (Docker Hub) |
| **Volume** | Storage outside the container that survives its deletion |

Containers share the host's Linux kernel (namespaces for isolation, cgroups for resource limits), so they are much lighter than virtual machines.

---

## Walkthrough

### 1. Search and install Docker

```bash
apt-cache search docker.io
sudo apt-get update
sudo apt-get install docker.io
```

### 2. List containers

```bash
docker ps       # running containers
docker ps -a    # all containers, including stopped ones
```

Running `docker ps` as a normal user gave `permission denied` on `/var/run/docker.sock`: the daemon was running, but the user had no access to its socket. Switching to root (`sudo su`) fixed it. The alternative is adding the user to the `docker` group.

The daemon can also be checked with:

```bash
systemctl status docker
```

### 3. Sign in to Docker Hub

```bash
docker login
```

### 4. Run an Nginx web container

```bash
docker pull nginx:latest
docker run -tid -p 8080:80 --name webcontainer nginx:latest
docker ps -a
```

| Flag | Meaning |
|---|---|
| `-t` | allocate a terminal |
| `-i` | keep input open |
| `-d` | detached (run in the background) |
| `-p 8080:80` | host port 8080 forwards to container port 80 |
| `--name` | readable container name |

Without `-d` the container runs in the foreground and occupies the terminal.

### 5. Inspect the container

```bash
docker inspect webcontainer
docker inspect --format '{{.NetworkSettings.IPAddress}}' webcontainer
```

### 6. Manage images and containers (Activity 1)

```bash
docker image ls
docker rm webcontainer          # add -f or stop it first if running
docker run -tid -p 8080:80 --name webcontainer nginx:latest
```

**First vs second launch:** the first time, the image is not on the machine, so Docker **pulls it from Docker Hub** layer by layer. The second time the image is already stored locally, so the container starts almost instantly with no download. Removing a container does not remove its image.

### 7. Shell access and editing the home page (Activity 2)

```bash
docker exec -ti webcontainer sh
cd /usr/share/nginx/html
ls
echo "<h1>Hello from my docker container!</h1>" > index.html
exit
```

The page is visible at `http://localhost:8080`.

The Nginx image has no `nano`, so the file is edited with `echo >`, or copied in from the host:

```bash
docker cp index.html webcontainer:/usr/share/nginx/html/index.html
```

This change only lives inside the container. If the container is removed, the page is lost. Volumes solve this.

### 8. Volumes (Activities 3 and 4)

```bash
docker volume                   # list volume sub-commands
docker volume create myvolume
docker volume ls
docker volume inspect myvolume
```

Run a container that mounts the volume on Nginx's web root. Port 8081 is used because 8080 is already taken by `webcontainer`:

```bash
docker run -tid --name tayssir -p 8081:80 \
  --mount source=myvolume,target=/usr/share/nginx/html nginx:latest
```

Edit the page from the host, directly in the volume's mountpoint:

```bash
nano /var/lib/docker/volumes/myvolume/_data/index.html
```

**Persistence test:** remove the container and recreate it with the same volume.

```bash
docker rm tayssir
docker run -tid --name tayssir -p 8081:80 \
  --mount source=myvolume,target=/usr/share/nginx/html nginx:latest
```

The customized page is still served at `http://localhost:8081`, because the data lives in the volume, not in the container.

### 9. Environment variables

```bash
docker run -tid --name envtest --env MYVAR="123456" nginx:latest
docker exec -it envtest /bin/bash
env        # shows MYVAR=123456
```

The variable belongs to that container only. The image is unchanged, so the same image can be launched with different settings.

---

## Command cheat sheet

```bash
# Images
docker pull nginx:latest
docker image ls
docker rmi nginx:latest

# Containers
docker run -tid --name X -p HOST:CONTAINER image
docker ps / docker ps -a
docker stop X / docker start X
docker rm X / docker rm -f X
docker exec -ti X sh
docker inspect X
docker logs X
docker cp file X:/path

# Volumes
docker volume create V
docker volume ls
docker volume inspect V
docker volume rm V
docker volume prune
```

## Clean up

```bash
docker rm -f webcontainer tayssir envtest
docker volume rm myvolume
```

## Key takeaways

- Containers are disposable. Images are reusable templates.
- `-p HOST:CONTAINER` is how a container's port becomes reachable from the host.
- Use volumes for data that must outlive a container.
- Use environment variables to configure containers without changing the image.

## Repository structure

```
docker-tp3-isi/
├── README.md
└── report/
    └── TP3_Docker_Report.pdf
```
