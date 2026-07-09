# 01. Linux Fundamentals

Linux is a family of operating systems built around the Linux kernel and a userspace made of shells, libraries, services, package managers, and applications. A distribution combines these pieces into an installable system with a defined release model.

## System model

```mermaid
flowchart TD
  User[User] --> Shell[Shell or GUI]
  Shell --> Tools[User-space tools]
  Tools --> Libs[Shared libraries]
  Libs --> Syscalls[System calls]
  Syscalls --> Kernel[Linux kernel]
  Kernel --> Hardware[CPU, memory, disks, network]
```

The shell does not "run Linux" by itself. It starts programs, connects input and output, expands variables and globs, and reports exit statuses. Programs request privileged operations through system calls handled by the kernel.

## Essential commands

```bash
pwd
ls -la
cd /etc
man systemctl
uname -a
id
```

## Filesystem basics

Linux exposes most resources as files or file-like interfaces. Regular files store bytes, directories map names to entries, device nodes represent hardware interfaces, and virtual filesystems such as `/proc` and `/sys` expose kernel state.

| Path | Purpose |
| --- | --- |
| `/bin`, `/usr/bin` | User commands |
| `/etc` | System configuration |
| `/home` | User home directories |
| `/var` | Variable data such as logs and queues |
| `/proc` | Process and kernel information |
| `/sys` | Device and kernel object information |

!!! tip "Best practice"
    Prefer reading manual pages and distribution documentation before changing files under `/etc`. Small configuration edits can alter boot, network, login, or security behavior.

!!! warning "Security note"
    Avoid running commands with `sudo` until you understand the exact file, process, or service being changed. Privilege makes mistakes persistent.

## Exercise

1. Run `id`, `groups`, and `umask`.
2. Explain what each command reveals about your account.
3. Find the manual page for `chmod` and identify the difference between symbolic and numeric modes.

## Lab: Inspect your system

```bash
printf 'Kernel: '; uname -r
printf 'Distribution: '; . /etc/os-release && echo "$PRETTY_NAME"
printf 'Shell: '; echo "$SHELL"
printf 'Init: '; ps -p 1 -o comm=
```

Expected result: you can name your kernel version, distribution, default shell, and init system.
