# Mkfs

*Attention*: While using `mkfs` to format your disk, it will **erase ALL** of your disk data.

## How to use `mkfs`

Basic grammar:

```bash
mkfs [options] device
```

For example:

```bash
sudo mkfs.ext4 /dev/sdb1
```

This will create a ext4 filesystem on `/dev/sdb1`.

Also, you can use:

```bash
sudo mkfs -t ext4 /dev/sdb1
```

This do the same thing.

### `mkfs.ext4` Options Table

| Option | Argument | Description |
|---|---|---|
| `-b` | `SIZE` | Set the filesystem block size (1024, 2048, or 4096 bytes). |
| `-C` | `SIZE` | Set the cluster size. |
| `-F` | — | Force filesystem creation, even if the target does not appear to be a partition. |
| `-L` | `LABEL` | Set the filesystem volume label. |
| `-m` | `PERCENT` | Set the percentage of blocks reserved for the superuser. |
| `-N` | `COUNT` | Specify the number of inodes. |
| `-O` | `FEATURES` | Enable or disable filesystem features. |
| `-E` | `PARAMETERS` | Set extended filesystem parameters. |
| `-i` | `BYTES` | Specify the bytes-per-inode ratio. |
| `-I` | `SIZE` | Set the inode size in bytes. |
| `-q` | — | Suppress normal output. |
| `-U` | `UUID` | Set the filesystem UUID. |
| `-n` | — | Display the filesystem creation parameters without creating a filesystem. |

Example:

```bash
mkfs.ext4 -L DATA -m 1 -b 4096 /dev/sdb1
```

### `mkfs.btrfs` Options Table

| Option | Argument | Description |
|---|---|---|
| `-L` | `LABEL` | Set the filesystem label. |
| `-U` | `UUID` | Set the filesystem UUID. |
| `-d` | `PROFILE` | Specify the data allocation profile (single, dup, raid0, raid1, raid10, raid5, raid6). |
| `-m` | `PROFILE` | Specify the metadata allocation profile. |
| `-M` | `PROFILE` | Specify the mixed data and metadata profile. |
| `-n` | `SIZE` | Set the nodesize. |
| `-s` | `SIZE` | Set the sectorsize. |
| `-O` | `FEATURES` | Enable or disable filesystem features. |
| `-R` | `OPTIONS` | Specify additional filesystem creation options. |
| `-f` | — | Force overwrite of an existing filesystem. |
| `-q` | — | Suppress output. |
| `-K` | — | Do not perform discard operations. |
| `--checksum` | `TYPE` | Specify the checksum algorithm. |
| `--csum` | `TYPE` | Alias for `--checksum`. |
| `--data` | `PROFILE` | Specify the data allocation profile. |
| `--metadata` | `PROFILE` | Specify the metadata allocation profile. |

Example:

```bash
mkfs.btrfs -L DATA -d single -m dup /dev/sdb1
```

### `mkfs.xfs` Options Table

| Option | Argument | Description |
|---|---|---|
| `-b` | `SIZE=VALUE` | Specify the filesystem block size. |
| `-d` | `OPTIONS` | Configure data section parameters. |
| `-i` | `OPTIONS` | Configure inode parameters. |
| `-l` | `OPTIONS` | Configure log section parameters. |
| `-L` | `LABEL` | Set the filesystem label. |
| `-m` | `OPTIONS` | Configure filesystem metadata parameters. |
| `-n` | `OPTIONS` | Configure naming parameters. |
| `-f` | — | Force overwrite of an existing filesystem. |
| `-K` | — | Do not perform discard operations. |
| `-q` | — | Suppress output. |
| `-N` | — | Display geometry information without creating the filesystem. |
| `-p` | `PROTSECT` | Specify the protection interval size. |
| `-r` | `OPTIONS` | Configure realtime section parameters. |
| `-s` | `SIZE=VALUE` | Specify the sector size. |

Example:

```bash
mkfs.xfs -L DATA -b size=4096 -m crc=1 /dev/sdb1
```

### `mkfs.vfat` Options Table

| Option | Argument | Description |
|---|---|---|
| `-F` | `SIZE` | Specify the FAT filesystem type (12, 16, or 32). |
| `-n` | `LABEL` | Set the volume label. |
| `-S` | `SIZE` | Set the logical sector size in bytes. |
| `-s` | `COUNT` | Set the number of sectors per cluster. |
| `-R` | `COUNT` | Specify the number of reserved sectors. |
| `-f` | `COUNT` | Set the number of FAT tables. |
| `-a` | — | Disable alignment of data structures. |
| `-I` | — | Ignore device size checks. |
| `-v` | — | Verbose output. |
| `-h` | — | Display help information. |

Example:

```bash
mkfs.vfat -F 32 -n EFI /dev/sdb1
```

### `mkfs.ntfs` Options Table

| Option | Argument | Description |
|---|---|---|
| `-F` | — | Force formatting even if the device appears to contain an existing filesystem. |
| `-Q` | — | Perform a quick format. |
| `-L` | `LABEL` | Set the volume label. |
| `-I` | — | Disable inode number usage. |
| `-c` | `SIZE` | Specify the cluster size. |
| `-f` | — | Perform a fast format. |
| `-n` | — | Do not actually create the filesystem. |
| `-q` | — | Suppress output. |
| `-v` | — | Verbose output. |

Example:

```bash
mkfs.ntfs -Q -L DATA /dev/sdb1
```

### `mkfs.f2fs` Options Table

| Option | Argument | Description |
|---|---|---|
| `-a` | `SIZE` | Set the segment alignment size. |
| `-b` | `SIZE` | Set the filesystem block size. |
| `-c` | `DEVICE` | Specify additional devices for multi-device configuration. |
| `-d` | `LEVEL` | Set the debugging level. |
| `-e` | `NAME` | Specify the extension list for hot/cold data identification. |
| `-f` | — | Force filesystem creation. |
| `-l` | `LABEL` | Set the filesystem label. |
| `-m` | — | Enable Android mode. |
| `-O` | `FEATURES` | Enable filesystem features. |
| `-q` | — | Suppress output. |
| `-r` | `SIZE` | Set the reserved segment count. |
| `-s` | `SIZE` | Specify the number of segments per section. |
| `-t` | `0/1` | Enable or disable discard support. |
| `-w` | `SIZE` | Set the number of blocks per segment. |

Example:

```bash
mkfs.f2fs -l DATA /dev/sdb1
```

### General `mkfs` Notes

| Command | Description |
|---|---|
| `mkfs -t TYPE DEVICE` | Create a filesystem of the specified type. |
| `mkfs.ext4 DEVICE` | Create an ext4 filesystem. |
| `mkfs.btrfs DEVICE` | Create a Btrfs filesystem. |
| `mkfs.xfs DEVICE` | Create an XFS filesystem. |
| `mkfs.vfat DEVICE` | Create a FAT filesystem. |
| `lsblk -f` | Display block devices and filesystem information. |
| `blkid DEVICE` | Display filesystem UUID, type, and label. |
| `wipefs -n DEVICE` | List existing filesystem signatures without erasing them. |

*Attention*: Filesystem creation options are implementation-specific. Always check the installed utility's manual page (`man mkfs.ext4`, `man mkfs.btrfs`, etc.) before using an option. Formatting a device destroys existing filesystem data.

### `mkfs.exfat` Options Table

| Option | Argument | Description |
|---|---|---|
| `-L` | `LABEL` | Set the filesystem volume label. |
| `-i` | `VOL_ID` | Set the volume serial number (volume ID). |
| `-b` | `SIZE` | Specify the cluster size in bytes. |
| `-c` | `SIZE` | Specify the number of sectors per cluster (depending on implementation, check the installed version). |
| `-s` | `SECTOR_SIZE` | Specify the sector size in bytes. |
| `-f` | — | Force filesystem creation, even if an existing filesystem is detected. |
| `-v` | — | Enable verbose output. |
| `-V` | — | Display version information. |
| `-h` | — | Display help information. |

Example:

```bash
mkfs.exfat -L DATA /dev/sdb1
```

Example with a custom cluster size:

```bash
mkfs.exfat -L DATA -b 131072 /dev/sdb1
```

### `mkfs.exfat` Notes

| Item | Description |
|---|---|
| Filesystem | exFAT |
| Typical Use Case | USB flash drives, SD cards, external storage devices. |
| Maximum File Size | 16 EiB (theoretical filesystem limit). |
| Journaling | Not supported. |
| Linux Support | Provided by the exfatprogs utilities and Linux kernel exFAT driver. |
| Formatting Utility | `mkfs.exfat` |
| Package | `exfatprogs` |

**Related Commands:**

| Command | Description |
|---|---|
| `fsck.exfat` | Check and repair an exFAT filesystem. |
| `dump.exfat` | Display exFAT filesystem metadata. |
| `tune.exfat` | Modify exFAT filesystem parameters. |
| `mkfs.exfat -V` | Display the installed utility version. |

*Attention*: Options may vary between exfatprogs versions. Consult `man mkfs.exfat` on the target system before using less common options. Formatting destroys existing filesystem data.

## What are the differences between `mkfs` and `fdisk`/`gdisk`?

Those 2 commands may get confused easily:

|Command|Feature|
|:-|:-|
|`fdisk`/`gdisk`|Create, delete and change partitions in disk partition table|
|`mkfs`|Create filesystem on partition or disk|
|`mount`|Mount filesystem to directory|
|`blkid`|Examine filesystem type of the device, UUID etc.|
|`lsblk`|Examine block device and it's level relations|

Their relation can be understanded as:

```txt
Physical Disk (/dev/sdb)
        |
        v
Partition (fdisk -> /dev/sdb1)
        |
        v
Filesystem (mkfs.ext4 -> ext4)
        |
        v
Mount Point (mount -> /mnt/data)
```