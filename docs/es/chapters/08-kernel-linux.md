# 08. El kernel de Linux

El kernel Linux administra planificacion de CPU, memoria, sistemas de archivos, red, controladores de dispositivos, hooks de seguridad y llamadas al sistema. Los programas de usuario interactuan con interfaces estables, no con funciones internas del kernel.

```mermaid
flowchart TD
  Programa[Programa de usuario] --> Glibc[Wrapper de biblioteca C]
  Glibc --> Syscall[ABI de llamada al sistema]
  Syscall --> Kernel[Subsistema del kernel]
  Kernel --> Driver[Controlador]
  Driver --> Dispositivo[Hardware o dispositivo virtual]
```

## Responsabilidades

| Area | Ejemplos |
| --- | --- |
| Planificacion | Decide que tarea corre en cada CPU |
| Memoria | Memoria virtual, page cache, swap |
| Sistemas de archivos | VFS, I/O de bloques, drivers de FS |
| Red | TCP/IP, ruteo, filtrado de paquetes |
| Seguridad | Credenciales, capabilities, LSM |
| Dispositivos | Drivers, interrupciones, hotplug |

## Inspeccion

```bash
uname -r
cat /proc/cmdline
lsmod
dmesg --level=err,warn
sysctl kernel.hostname
```

!!! tip "Buena practica"
    Cambia parametros del kernel mediante archivos gestionados como `/etc/sysctl.d/*.conf`.

!!! warning "Nota de seguridad"
    Cargar modulos arbitrarios equivale a ejecutar codigo con privilegios del kernel.

## Ejercicio

Compara `/proc/meminfo`, `free -h` y `vmstat 1 3`. Explica como la page cache cambia el significado de "memoria libre".

## Laboratorio: Trazar una syscall

```bash
strace -e openat,read,write uname -r
```
