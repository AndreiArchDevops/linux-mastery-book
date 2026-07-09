# Labs

These labs are designed for a local virtual machine or disposable cloud instance. Do not run destructive storage, firewall, or account-management commands on production hosts.

## Lab 1: Build a system inventory

Goal: produce a short inventory report.

```bash
{
  date
  hostnamectl
  uname -a
  lsblk -f
  ip addr
  systemctl --failed
} > inventory.txt
```

Deliverable: `inventory.txt` plus a paragraph explaining the host role and visible risks.

## Lab 2: Harden a development SSH server

1. Create a non-root user for SSH access.
2. Add the user to a controlled login group.
3. Configure SSH to deny root login and password login.
4. Validate with `sshd -t`.
5. Reload the service without closing the active session.

## Lab 3: Containerize a static site

Create `Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY site/ /usr/share/nginx/html/
```

Build and test:

```bash
docker build -t static-site-lab .
docker run --rm -p 8080:80 static-site-lab
curl http://127.0.0.1:8080
```

## Lab 4: Diagnose a slow command

Use `time`, `strace`, and shell logging to identify whether a slow command is CPU-bound, I/O-bound, waiting on network, or blocked by permissions.
