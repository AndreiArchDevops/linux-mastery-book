# 03. Procesos y servicios

Un proceso es un programa en ejecucion con memoria, archivos abiertos, credenciales, variables de entorno y estado de planificacion. Los servicios son procesos de larga duracion administrados por un sistema init, normalmente `systemd` en distribuciones modernas.

```mermaid
stateDiagram-v2
  [*] --> creado
  creado --> ejecutando
  ejecutando --> dormido
  dormido --> ejecutando
  ejecutando --> detenido
  ejecutando --> zombie
  zombie --> recolectado
  recolectado --> [*]
```

## Inspeccion

```bash
ps aux --sort=-%mem | head
pgrep -a ssh
top
pstree -p
```

`SIGTERM` solicita apagado ordenado. `SIGKILL` termina la ejecucion de inmediato y el proceso no puede interceptarlo.

## Servicios con systemd

```bash
systemctl status ssh
systemctl list-units --type=service --state=running
journalctl -u ssh --since "1 hour ago"
```

```ini
[Unit]
Description=Servidor HTTP de ejemplo
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 -m http.server 8080
WorkingDirectory=/srv/example
Restart=on-failure
User=www-data

[Install]
WantedBy=multi-user.target
```

!!! tip "Buena practica"
    Ejecuta servicios con usuarios dedicados y el minimo privilegio necesario.

!!! warning "Nota de seguridad"
    Evita unidades que dependan de directorios escribibles por usuarios sin privilegios.

## Ejercicio

Elige un servicio activo e identifica su usuario, politica de reinicio y ubicacion de logs.

## Laboratorio: Servicio temporal

```bash
mkdir -p /tmp/linux-lab
echo "hola desde systemd-run" > /tmp/linux-lab/index.html
systemd-run --user --unit linux-lab --working-directory /tmp/linux-lab python3 -m http.server 8088
systemctl --user status linux-lab
curl http://127.0.0.1:8088
systemctl --user stop linux-lab
```
