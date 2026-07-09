# 05. Security and Hardening

Linux security is a collection of controls: accounts, permissions, capabilities, mandatory access control, patching, logging, network policy, and operational discipline.

```mermaid
flowchart LR
  Identity[Identity] --> Authorization[Permissions and sudo]
  Authorization --> Isolation[Namespaces, cgroups, MAC]
  Isolation --> Monitoring[Logs and audit]
  Monitoring --> Response[Patch and rotate secrets]
```

## Account hygiene

```bash
getent passwd
sudo passwd -l olduser
sudo usermod -aG sudo adminuser
sudo -l
```

Use `sudo` rules that grant specific commands where possible. Avoid sharing passwords or long-lived root shells.

## File and service hardening

```bash
find / -perm -4000 -type f 2>/dev/null
systemctl list-unit-files --state=enabled
sudo ss -tulpn
```

!!! tip "Best practice"
    Keep a short hardening checklist per server role. A database host, CI runner, workstation, and public web server need different controls.

!!! warning "Security note"
    Do not store secrets in shell history, Dockerfiles, GitHub Actions logs, or repository files. Use environment-scoped secret managers and rotate exposed credentials immediately.

## SSH baseline

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowGroups ssh-users
```

Restart SSH only after validating the configuration and keeping an existing session open.

```bash
sudo sshd -t
sudo systemctl reload ssh
```

## Exercise

Review `/etc/sudoers` with `sudo visudo -c` and explain why syntax validation matters before logout.

## Lab: Audit local exposure

```bash
hostnamectl
sudo ss -tulpn
systemctl --failed
journalctl -p warning --since today
```

Write a short report listing exposed services, failed units, and warnings that need follow-up.
