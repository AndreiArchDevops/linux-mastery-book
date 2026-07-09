# 02. Sistemas de archivos y almacenamiento

El almacenamiento en Linux esta organizado por capas. Las aplicaciones escriben archivos, los archivos viven en sistemas de archivos, los sistemas de archivos usan dispositivos de bloque o virtuales, y esos dispositivos apuntan a hardware, red o volumenes cifrados.

```mermaid
flowchart BT
  App[Aplicacion] --> VFS[Capa VFS]
  VFS --> FS[ext4, XFS, Btrfs, tmpfs]
  FS --> Bloque[Capa de bloques]
  Bloque --> DM[dm-crypt, LVM, RAID]
  DM --> Disco[NVMe, SATA, disco virtual]
```

## Inspeccion

```bash
lsblk -f
findmnt
df -h
du -sh /var/log
stat /etc/passwd
```

## Permisos

```bash
touch informe.txt
chmod 640 informe.txt
chown "$USER:$USER" informe.txt
ls -l informe.txt
```

Los permisos combinan propietario, grupo, bits de modo, ACLs opcionales y opciones de montaje.

!!! tip "Buena practica"
    Usa grupos para acceso compartido en lugar de permisos amplios como `777`.

!!! warning "Nota de seguridad"
    Los directorios escribibles por todos necesitan sticky bit si varios usuarios comparten la ubicacion. `/tmp` suele usar modo `1777`.

## Montaje

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
sudo umount /mnt/data
```

## Ejercicio

Crea un directorio `equipo`, habilita escritura de grupo y explica la diferencia entre `chmod 770 equipo` y `chmod 2770 equipo`.

## Laboratorio: Sistema de archivos loopback

```bash
dd if=/dev/zero of=lab-disk.img bs=1M count=64
mkfs.ext4 lab-disk.img
mkdir -p mnt-lab
sudo mount -o loop lab-disk.img mnt-lab
echo "laboratorio de almacenamiento" | sudo tee mnt-lab/README.txt
findmnt "$PWD/mnt-lab"
sudo umount mnt-lab
```
