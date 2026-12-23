# LVM (Logical Volume Manager)

**LVM**(Logical Volume Manager) is a disk storage management feature. It allows you to let several physical disk or partition connect together, and separate storage fiexible

## Basic Architecture of LVM

LVM is usually structured by 3 levels:

```txt
LV - Logical Volume_______________________________
|                                                 |
|   The storage device which the fs actually use  |
|                                                 |
|     LV root     LV home     LV data             |
|      50GB        100GB       150GB              |
|_________________________________________________|
        ^
        |
        v
VG - Volume Group_________________________________
|                                                 |
|   Storage pool, LV distribute space from here   |
|                                                 |
|                     300 GB                      |
|                                                 |
|_________________________________________________|
        ^
        |
        v
PV - Physical Volume______________________________
|                                                 |
|   The device which gives storage space          |
|                                                 |
|       /dev/sda1               /dev/sdb1         |
|         200GB                   100GB           |
|_________________________________________________|
```

Three important concepts:

|Short Form|Full Name|
|:-|:-|:-|
|PV|Physical Volume|
|VG|Volume Group|
|LV|Logical Volume|

## Why Using LVM

Assuming you have a 1 TB SSD.

Traditional partition:

```txt
/dev/sda
├── /dev/sda1  100 GB  /
├── /dev/sda2  400 GB  /home
└── /dev/sda3  500 GB  /data
```

If the `/home` partition is out of space, but `/data` still have 400 GB free space.

In traditional needs to move partition, change filesystem, with a lot of busy work

LVM can do:

- Dynamic extend LV.
- Shrink LV (need to consider filesystem support and data safety).
- Make multiple disk into one storage resources pool.
- Put a new disk into existing VG.
- Create snapshots.
- More dynamic to allowcate storage space.

For example:

```txt
VG: ubuntu-vg (1 TB)
│
├── LV: root   100 GB
├── LV: home   300 GB
└── Free       600 GB
```

After your `/home` partition is running out of space, can take space from free space of a VG.

## Useful LVM Commands

### Examine LVM Info

```bash
pvs             # Examine PV
vgs             # Examine VG
lvs             # Examine LV

pvdisplay
vgdisplay
lvdisplay
```

### Create LVM

Assuming using `/dev/sdb`:

```bash
# 1. Create PV
pvcreate /dev/sdb

# 2. Create VG
vgcreate vg_data /dev/sdb

# 3. Create LV
lvcreate -L 50G -n lv_storage vg_data

# 4. Create filesystem
mkfs.ext4 /dev/vg_data/lv_storage

# 5. Mount
mount /dev/vg_data/lv_storage /mnt
```

### Extend LV

For example, extend LV by 20 GB:

```bash
lvextend -L +20G /dev/vg_data/lv_storage
```

If using `ext4` filesystem, can also extend filesystem:

```bash
lvextend -r -L +20G /dev/vg_data/lv_storage
```

`-r` Will change filesystem size automatically.

## Differences Between LVM and Normal Partition

|Function|Normal Partition|LVM|
|:-|:-|:-|
|Dynamic space allocation|Not dynamic|Dynamic|
|Cross-Disk|Not supported|Supported|
|Online extend|Restricted|Supported(depends on fs)|
|Snapshot|Depends on other features|Native supported|
|Management complexity|Low|High|
|Storage resources pool|No|Yes|

## A Easy to Overlooked Concept: PE and LE

There are 2 important concepts in LVM:

- PE (Physical Extent): The basic allocation unit of PV
- LE (Logical Extent): The basic allocation unit of LV

PE size will be specified while creating PE (usually 4 MiB).

For example:

```txt
PE Size = 4 MiB

LV Size = 1 GiB

LE Count - 1024 / 4 = 256
```

In normal LVM configurations, 1 LE = 1 PE.

## Summary

You can assume that LVM is a storage virtualization level of Linux.

- PV: Raw materials (disk).
- VG: Resources pool.
- LV: Virtual disk splitted from VG.
- Filesystem: Created on LV, for saving files.

It's biggest value is not speeding up the disk, it makes more dynamic on Linux storage space management.