# Laboratorios

Estos laboratorios estan pensados para una maquina virtual local o una instancia cloud descartable. No ejecutes comandos destructivos de almacenamiento, firewall o cuentas en produccion.

## Laboratorio 1: Inventario del sistema

```bash
{
  date
  hostnamectl
  uname -a
  lsblk -f
  ip addr
  systemctl --failed
} > inventario.txt
```

Entregable: `inventario.txt` y un parrafo con el rol del host y riesgos visibles.

## Laboratorio 2: Endurecer SSH de desarrollo

1. Crea un usuario no root.
2. Agregalo a un grupo de acceso controlado.
3. Configura SSH para negar root y contrasenas.
4. Valida con `sshd -t`.
5. Recarga el servicio sin cerrar la sesion activa.

## Laboratorio 3: Sitio estatico en contenedor

```dockerfile
FROM nginx:alpine
COPY site/ /usr/share/nginx/html/
```

```bash
docker build -t static-site-lab .
docker run --rm -p 8080:80 static-site-lab
curl http://127.0.0.1:8080
```

## Laboratorio 4: Diagnosticar un comando lento

Usa `time`, `strace` y logs de shell para identificar si un comando lento depende de CPU, I/O, red o permisos.
