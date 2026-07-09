# 09. Observabilidad y rendimiento

La observabilidad es la capacidad de entender un sistema mediante sus senales externas: logs, metricas, trazas, perfiles y eventos. El trabajo de rendimiento empieza midiendo.

```mermaid
flowchart LR
  Sintoma[Sintoma] --> Senal[Recolectar senales]
  Senal --> Hipotesis[Formar hipotesis]
  Hipotesis --> Prueba[Prueba enfocada]
  Prueba --> Cambio[Cambio minimo util]
  Cambio --> Verificar[Verificar resultado]
```

## Primeros comandos

```bash
uptime
free -h
vmstat 1 5
iostat -xz 1 3
sudo journalctl -p warning --since "30 min ago"
```

## Cuellos de botella

| Sintoma | Primeras revisiones |
| --- | --- |
| CPU alta | `top`, `pidstat`, `perf top` |
| Presion de memoria | `free`, `vmstat`, logs de OOM |
| Latencia de disco | `iostat -xz`, `iotop`, logs de FS |
| Demora de red | `ss`, `ping`, `mtr`, logs de aplicacion |

!!! tip "Buena practica"
    Mantén una linea base de CPU, memoria, disco, red y latencia.

!!! warning "Nota de seguridad"
    La salida de diagnostico puede contener usuarios, rutas, tokens, IPs y argumentos.

## Ejercicio

Ejecuta `vmstat 1 5` en reposo y bajo carga de CPU. Compara las columnas `r`, `us`, `sy` e `id`.

## Laboratorio: Observar un proceso

```bash
sleep 60 &
pid=$!
ps -p "$pid" -o pid,ppid,stat,cmd
lsof -p "$pid" 2>/dev/null | head
kill "$pid"
```
