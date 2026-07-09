# 08. The Linux Kernel

The Linux kernel manages CPU scheduling, memory, filesystems, networking, device drivers, security hooks, and system calls. User-space programs interact with it through stable interfaces rather than calling kernel functions directly.

```mermaid
flowchart TD
  Program[User program] --> Glibc[C library wrapper]
  Glibc --> Syscall[System call ABI]
  Syscall --> Kernel[Kernel subsystem]
  Kernel --> Driver[Device driver]
  Driver --> Device[Hardware or virtual device]
```

## Kernel responsibilities

| Area | Examples |
| --- | --- |
| Scheduling | Decides which task runs on each CPU |
| Memory | Virtual memory, page cache, swapping |
| Filesystems | VFS, block I/O, filesystem drivers |
| Networking | TCP/IP stack, routing, packet filtering |
| Security | Credentials, capabilities, LSM hooks |
| Devices | Drivers, interrupts, hotplug events |

## Inspecting kernel state

```bash
uname -r
cat /proc/cmdline
lsmod
dmesg --level=err,warn
sysctl kernel.hostname
```

## Modules

Kernel modules extend a running kernel with drivers or features.

```bash
modinfo overlay
lsmod | grep overlay
```

!!! tip "Best practice"
    Change kernel parameters through managed configuration files, such as `/etc/sysctl.d/*.conf`, so changes are reviewable and survive reboot.

!!! warning "Security note"
    Loading arbitrary kernel modules gives code kernel-level privileges. Restrict module loading on hardened systems and prefer signed modules where supported.

## Exercise

Compare `/proc/meminfo`, `free -h`, and `vmstat 1 3`. Explain how the page cache changes the meaning of "free memory."

## Lab: Trace a syscall

```bash
strace -e openat,read,write uname -r
```

Identify which files the command opens and which system calls write output to the terminal.
