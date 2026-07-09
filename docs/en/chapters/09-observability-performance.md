# 09. Observability and Performance

Observability is the ability to understand a system from its external signals: logs, metrics, traces, profiles, and events. Performance work begins with measurement, not guesses.

```mermaid
flowchart LR
  Symptom[Symptom] --> Signal[Collect signals]
  Signal --> Hypothesis[Form hypothesis]
  Hypothesis --> Test[Run focused test]
  Test --> Change[Apply smallest useful change]
  Change --> Verify[Verify result]
```

## First commands

```bash
uptime
free -h
vmstat 1 5
iostat -xz 1 3
sudo journalctl -p warning --since "30 min ago"
```

Install packages such as `sysstat`, `strace`, `lsof`, and `perf` as needed.

## Common bottlenecks

| Symptom | First checks |
| --- | --- |
| High CPU | `top`, `pidstat`, `perf top` |
| Memory pressure | `free`, `vmstat`, OOM logs |
| Disk latency | `iostat -xz`, `iotop`, filesystem logs |
| Network delay | `ss`, `ping`, `mtr`, application logs |

!!! tip "Best practice"
    Keep a baseline for normal CPU, memory, disk, network, and latency. Troubleshooting is faster when you know what "normal" looks like.

!!! warning "Security note"
    Diagnostic output can contain hostnames, usernames, paths, tokens, IP addresses, and command arguments. Scrub logs before sharing them publicly.

## Exercise

Run `vmstat 1 5` on an idle system and under a CPU-heavy command. Compare the `r`, `us`, `sy`, and `id` columns.

## Lab: Observe a process

```bash
sleep 60 &
pid=$!
ps -p "$pid" -o pid,ppid,stat,cmd
lsof -p "$pid" 2>/dev/null | head
kill "$pid"
```
