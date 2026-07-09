# 05. Seguridad y endurecimiento

La seguridad en Linux combina cuentas, permisos, capabilities, control de acceso obligatorio, parches, registros, politica de red y disciplina operativa.

```mermaid
flowchart LR
  Identidad[Identidad] --> Autorizacion[Permisos y sudo]
  Autorizacion --> Aislamiento[Namespaces, cgroups, MAC]
  Aislamiento --> Monitoreo[Logs y auditoria]
  Monitoreo --> Respuesta[Parches y rotacion de secretos]
```

## Higiene de cuentas

```bash
getent passwd
sudo passwd -l olduser
sudo usermod -aG sudo adminuser
sudo -l
```

Usa reglas de `sudo` especificas cuando sea posible. Evita compartir contrasenas o shells de root de larga duracion.

## Endurecimiento de archivos y servicios

```bash
find / -perm -4000 -type f 2>/dev/null
systemctl list-unit-files --state=enabled
sudo ss -tulpn
```

!!! tip "Buena practica"
    Mantén una lista corta de endurecimiento por rol de servidor.

!!! warning "Nota de seguridad"
    No guardes secretos en historial de shell, Dockerfiles, logs de GitHub Actions ni archivos del repositorio.

## Linea base de SSH

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowGroups ssh-users
```

```bash
sudo sshd -t
sudo systemctl reload ssh
```

## Ejercicio

Revisa `/etc/sudoers` con `sudo visudo -c` y explica por que validar sintaxis antes de cerrar sesion importa.

## Laboratorio: Auditoria local

```bash
hostnamectl
sudo ss -tulpn
systemctl --failed
journalctl -p warning --since today
```
