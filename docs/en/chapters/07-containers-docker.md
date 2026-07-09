# 07. Containers with Docker

Containers package a process with a filesystem image and run it with Linux isolation features such as namespaces, cgroups, capabilities, and mounts. Docker provides developer-friendly tooling around these primitives.

```mermaid
flowchart TD
  Image[Container image] --> Container[Running container]
  Container --> NS[Namespaces]
  Container --> CG[cgroups]
  Container --> Caps[Capabilities]
  Container --> Mounts[Bind mounts and volumes]
  NS --> Kernel[Host Linux kernel]
  CG --> Kernel
  Caps --> Kernel
  Mounts --> Kernel
```

## Minimal Dockerfile

```dockerfile
FROM debian:stable-slim
RUN apt-get update \
  && apt-get install -y --no-install-recommends curl ca-certificates \
  && rm -rf /var/lib/apt/lists/*
USER nobody
CMD ["curl", "--version"]
```

## Build and run

```bash
docker build -t linux-handbook-curl .
docker run --rm linux-handbook-curl
```

## Compose example

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    read_only: true
    tmpfs:
      - /var/cache/nginx
      - /var/run
```

!!! tip "Best practice"
    Use small base images, pin important versions, remove package-manager caches, and run as a non-root user when the application permits it.

!!! warning "Security note"
    A container is not a virtual machine. Containers share the host kernel, so kernel vulnerabilities and dangerous mounts can break isolation.

## Exercise

Explain the difference between a bind mount and a named volume. Give one development use case and one production use case.

## Lab: Inspect isolation

```bash
docker run --rm alpine sh -c 'hostname; id; cat /proc/1/status | head'
docker run --rm --cpus=0.5 --memory=128m alpine sh -c 'cat /sys/fs/cgroup/memory.max 2>/dev/null || true'
```
