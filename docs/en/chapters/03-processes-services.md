# 03. Processes and Services

A process is a running program with memory, open files, credentials, environment variables, and scheduling state. Services are long-running processes managed by an init system, most commonly `systemd` on modern distributions.

```mermaid
stateDiagram-v2
  [*] --> created
  created --> running
  running --> sleeping
  sleeping --> running
  running --> stopped
  running --> zombie
  zombie --> reaped
  reaped --> [*]
```

## Process inspection

```bash
ps aux --sort=-%mem | head
pgrep -a ssh
top
pstree -p
```

Signals ask processes to change state. `SIGTERM` requests graceful shutdown; `SIGKILL` ends execution immediately and cannot be handled by the process.

```bash
kill -TERM 1234
kill -KILL 1234
```

## Services with systemd

```bash
systemctl status ssh
systemctl list-units --type=service --state=running
journalctl -u ssh --since "1 hour ago"
```

Example service unit:

```ini
[Unit]
Description=Example HTTP server
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 -m http.server 8080
WorkingDirectory=/srv/example
Restart=on-failure
User=www-data

[Install]
WantedBy=multi-user.target
```

!!! tip "Best practice"
    Run services as dedicated users with the least privileges needed. Store operational logs in the journal or `/var/log`, not in arbitrary home directories.

!!! warning "Security note"
    Avoid `ExecStart` scripts that depend on writable directories controlled by unprivileged users. That pattern can turn service restarts into privilege escalation opportunities.

## Exercise

Find a running service, inspect its unit file, and identify its user, restart policy, and log location.

## Lab: Run a temporary service

```bash
mkdir -p /tmp/linux-lab
echo "hello from systemd-run" > /tmp/linux-lab/index.html
systemd-run --user --unit linux-lab --working-directory /tmp/linux-lab python3 -m http.server 8088
systemctl --user status linux-lab
curl http://127.0.0.1:8088
systemctl --user stop linux-lab
```
