# 01. Fundamentos de Linux

Linux es una familia de sistemas operativos construidos alrededor del kernel Linux y un espacio de usuario compuesto por shells, bibliotecas, servicios, gestores de paquetes y aplicaciones. Una distribucion combina estas piezas en un sistema instalable con un modelo de versiones definido.

```mermaid
flowchart TD
  Usuario[Usuario] --> Shell[Shell o interfaz grafica]
  Shell --> Herramientas[Herramientas de usuario]
  Herramientas --> Bibliotecas[Bibliotecas compartidas]
  Bibliotecas --> Syscalls[Llamadas al sistema]
  Syscalls --> Kernel[Kernel Linux]
  Kernel --> Hardware[CPU, memoria, discos, red]
```

## Comandos esenciales

```bash
pwd
ls -la
cd /etc
man systemctl
uname -a
id
```

El shell inicia programas, conecta entrada y salida, expande variables y patrones, y reporta codigos de salida. Los programas piden operaciones privilegiadas al kernel mediante llamadas al sistema.

## Estructura de directorios

| Ruta | Proposito |
| --- | --- |
| `/bin`, `/usr/bin` | Comandos de usuario |
| `/etc` | Configuracion del sistema |
| `/home` | Directorios personales |
| `/var` | Datos variables como logs y colas |
| `/proc` | Informacion de procesos y kernel |
| `/sys` | Informacion de dispositivos y objetos del kernel |

!!! tip "Buena practica"
    Lee las paginas de manual y la documentacion de tu distribucion antes de modificar archivos bajo `/etc`.

!!! warning "Nota de seguridad"
    No uses `sudo` hasta entender que archivo, proceso o servicio cambiara el comando.

## Ejercicio

1. Ejecuta `id`, `groups` y `umask`.
2. Explica que revela cada comando sobre tu cuenta.
3. Busca la pagina de manual de `chmod` e identifica la diferencia entre modos simbolicos y numericos.

## Laboratorio: Inspeccion del sistema

```bash
printf 'Kernel: '; uname -r
printf 'Distribucion: '; . /etc/os-release && echo "$PRETTY_NAME"
printf 'Shell: '; echo "$SHELL"
printf 'Init: '; ps -p 1 -o comm=
```
