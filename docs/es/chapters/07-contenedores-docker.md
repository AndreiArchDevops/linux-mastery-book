# 07. Contenedores con Docker

Los contenedores empaquetan un proceso con una imagen de sistema de archivos y lo ejecutan con aislamiento de Linux: namespaces, cgroups, capabilities y montajes. Docker ofrece herramientas comodas sobre esas primitivas.

```mermaid
flowchart TD
  Imagen[Imagen] --> Contenedor[Contenedor en ejecucion]
  Contenedor --> NS[Namespaces]
  Contenedor --> CG[cgroups]
  Contenedor --> Caps[Capabilities]
  Contenedor --> Montajes[Bind mounts y volumenes]
  NS --> Kernel[Kernel del host]
  CG --> Kernel
  Caps --> Kernel
  Montajes --> Kernel
```

## Dockerfile minimo

```dockerfile
FROM debian:stable-slim
RUN apt-get update \
  && apt-get install -y --no-install-recommends curl ca-certificates \
  && rm -rf /var/lib/apt/lists/*
USER nobody
CMD ["curl", "--version"]
```

## Construccion

```bash
docker build -t linux-handbook-curl .
docker run --rm linux-handbook-curl
```

## Compose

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

!!! tip "Buena practica"
    Usa imagenes pequenas, fija versiones importantes, elimina caches y ejecuta como usuario no root cuando sea posible.

!!! warning "Nota de seguridad"
    Un contenedor no es una maquina virtual. Comparte el kernel del host.

## Ejercicio

Explica la diferencia entre bind mount y volumen nombrado. Da un caso de desarrollo y uno de produccion.

## Laboratorio: Inspeccion de aislamiento

```bash
docker run --rm alpine sh -c 'hostname; id; cat /proc/1/status | head'
docker run --rm --cpus=0.5 --memory=128m alpine sh -c 'cat /sys/fs/cgroup/memory.max 2>/dev/null || true'
```
