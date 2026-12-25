# Filesystem

## Linux Filesystems

- **btrfs**: A newer, high-performance filesystem that supports files up to 16 exbibytes(EiB) in size, and a total filesystem size of 16 EiB. It also can perform its own form of Redundant Array of Inexpensive Disks (RAID) as well as logical volume management (LVM) and subvolumes. It includes additional advanced features such as built-in snapshots for backup, improved fault tolerance, and data compression on the fly.

- **ecryptfs**: The Enterprise Cryptographic Filesystem (eCryptfs) applies a Portable Operating System Interface (POSIX)–compliant encryption protocol to data before storing it on the device. This provides a layer of protection for data stored on the device. Only the operating system that created the filesystem can read data from it.

- **ext3**: Also called ext3fs, this is a descendant of the original Linux ext filesystem. It supports files up to 2 tebibytes (TiB), with a total filesystem size of 16 TiB. It supports journaling, as well as faster startup and recovery.

- **ext4**: Also called ext4fs, it’s the current version of the original Linux filesystem. It supports files up to 16 TiB, with a total filesystem size of 1 EiB. It also supports journaling and utilizes improved performance features.

- **reiserFS**: Created before the Linux ext3fs filesystem and commonly used on older Linux systems, it provides features now found in ext3fs and ext4fs. Linux has dropped support for the most recent version, reiser4fs.

- **swap**: The swap filesystem allows you to create virtual memory for your system using space on a physical drive. The system can then swap data out of normal memory into the swap space, providing a method of adding additional memory to your system. This is not intended for storing persistent data.

## Non-Linux Filesystems

- **CIFS**: The Common Internet Filesystem (CIFS) is a filesystem protocol created by Microsoft for reading and writing data across a network using a network storage device. It was released to the public for use on all operating systems.

- **exFAT**: The Extended File Allocation Table is a filesystem built on the original Microsoft FAT table architecture, and it’s commonly used to format USB devices and SD cards.

- **HFS**: The Hierarchical Filesystem (HFS) was developed by Apple for its Mac systems. Linux can also interact with the more advanced HFS+ filesystem.

- **ISO-9660**: The ISO-9660 standard is used for creating filesystems on CD-ROM devices.

- **NFS**: The Network Filesystem (NFS) is an open source standard for reading and writing data across a network using a network storage device.

- **NTFS**: The New Technology Filesystem (NTFS) is the filesystem used by the Microsoft NT operating system and subsequent versions of Windows. Linux can read and write data on an NTFS partition as of kernel 2.6.x.

- **SMB**: The Server Message Block (SMB) filesystem was created by Microsoft as a proprietary filesystem used for network storage and interacting with other network devices (such as printers). Support for SMB allows Linux clients and servers to interact with Microsoft clients and servers on a network.

- **UDF**: The Universal Disk Format (UDF) is commonly used on DVD-ROM devices for storing data. Linux can both read data from a DVD and write data to a DVD using this filesystem.

- **VFAT**: The Virtual File Allocation Table (VFAT) is an extension of the original Micro-
soft File Allocation Table (FAT) filesystem. It’s not commonly used on drives but is
often used for removable storage devices such as USB memory sticks.

- **XFS**: The X Filesystem (XFS) was created by Silicon Graphics for their (now defunct) advanced graphical workstations. The filesystem provided advanced high-performance features that makes it still popular in Linux.

- **ZFS**: The Zettabyte Filesystem (ZFS) was created by Sun Microsystems (now part of Oracle) for its Unix workstations and servers. Another high-performance filesystem, it has features similar to the btrfs Linux filesystem.