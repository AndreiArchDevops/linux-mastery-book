# 02. Filesystems and Storage

Storage on Linux is layered. Applications write files, files live in filesystems, filesystems sit on block devices or virtual devices, and devices map to hardware, network storage, or encrypted volumes.

```mermaid
flowchart BT
  App[Application writes data] --> VFS[VFS layer]
  VFS --> FS[ext4, XFS, Btrfs, tmpfs]
  FS --> Block[Block layer]
  Block --> DM[dm-crypt, LVM, RAID]
  DM --> Disk[NVMe, SATA, virtual disk]
```

## Inspecting storage

```bash
lsblk -f
findmnt
df -h
du -sh /var/log
stat /etc/passwd
```

## Permissions

Linux permissions combine ownership, mode bits, optional ACLs, and mount options. The classic mode bits are readable with `ls -l`.

```bash
touch report.txt
chmod 640 report.txt
chown "$USER:$USER" report.txt
ls -l report.txt
```

!!! note "Best practice"
    Use groups for shared access instead of broad permissions such as `777`. A directory with mode `2770` can preserve the group owner for team files.

!!! warning "Security note"
    World-writable directories need the sticky bit when users share the same location. `/tmp` is commonly `1777`, which prevents users from deleting files they do not own.

## Mounting example

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
sudo umount /mnt/data
```

## Exercise

Create a directory called `team`, assign group write permission, and explain why `chmod 770 team` and `chmod 2770 team` behave differently for new files.

## Lab: Create a loopback filesystem

```bash
dd if=/dev/zero of=lab-disk.img bs=1M count=64
mkfs.ext4 lab-disk.img
mkdir -p mnt-lab
sudo mount -o loop lab-disk.img mnt-lab
echo "storage lab" | sudo tee mnt-lab/README.txt
findmnt "$PWD/mnt-lab"
sudo umount mnt-lab
```

Remove `lab-disk.img` only after unmounting it.
