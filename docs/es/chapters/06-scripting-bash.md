# 06. Scripting con Bash

Bash es util para unir comandos, revisar archivos, transformar texto y automatizar operaciones repetibles. No es la mejor opcion para estructuras de datos complejas o aplicaciones grandes.

```mermaid
flowchart TD
  Inicio[Argumentos] --> Validar[Validar]
  Validar --> Trabajo[Ejecutar comandos]
  Trabajo --> Estado[Comprobar salida]
  Estado --> Reporte[Imprimir resultado]
```

## Plantilla

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
  printf 'Uso: %s RUTA\n' "$0" >&2
}

if [[ $# -ne 1 ]]; then
  usage
  exit 2
fi

target=$1
if [[ ! -d "$target" ]]; then
  printf 'error: no es un directorio: %s\n' "$target" >&2
  exit 1
fi

find "$target" -maxdepth 1 -type f -printf '%f\n' | sort
```

## Comillas

```bash
nombre="informe trimestral.txt"
cat "$nombre"
```

Siempre cita expansiones de variables salvo que quieras division de palabras y expansion de glob.

!!! tip "Buena practica"
    Haz que los scripts sean idempotentes cuando sea posible.

!!! warning "Nota de seguridad"
    Nunca evalues entrada no confiable con `eval`.

## Ejercicio

Escribe un script que reciba un directorio e imprima los cinco archivos regulares mas grandes.

## Laboratorio: Verificador de servicios

```bash
#!/usr/bin/env bash
set -euo pipefail

services=(ssh cron)
for service in "${services[@]}"; do
  if systemctl is-active --quiet "$service"; then
    printf '%s: ok\n' "$service"
  else
    printf '%s: no activo\n' "$service"
  fi
done
```
