<a id="top"></a>

# Basic Commands List

This is a categorized command list with simple explainations

## Table of Contents

- [1. File and Folder Management](#1)
- [2. File Content Processing](#2)
- [3. User and Permission Management](#3)
- [4. System Information and Monitoring](#4)
- [5. Process Management](#5)
- [6. Disk and Filesystem](#6)
- [7. Network Management](#7)
- [8. Package Management](#8)
- [9. Shell and Command Interpretation](#9)
- [10. Service and Boot Management](#10)
- [11. Logging and Troubleshooting](#11)
- [12. Documentation and Help](#12)

## Legend

> Category introduce

`command` - Explainations

<a id ="1"></a>

## 1. File and Folder Management

[Back to Top](#top)

> Create, delete, duplicate, move and find file and folder.

`ls` - List folder contents

`cd` - Change current working folder

`pwd` - Output current directory

`mkdir` - Create directory

`rmdir` - Remove empty directory

`cp` - Duplicate File

`mv` - Move or rename

`rm` - Remove file

`find` - Find file in realtime

`locate` - Fild file based on generated directory tree

`tree` - Directory tree

`ln` - Create symlink

`install` - Copy files and set attributes or permissions

`gzip` - Gzip compression

`gunzip` - Gzip extration

`zcat` - Output extracted GZip content as stdout

`bzip2` - BZip2 compression

`bunzip2` - BZip2 extraction

`bzcat` - Output extracted BZip2 content as stdout

`xz` - XZ compression

`unxz` - XZ extraction

`xzcat` - Output extracted XZ content as stdout

`zip` - Zip compression

`unzip` - Zip extraction

`7z` - 7Z compression / extraction

`cpio` - Archive file or get file from archive

`tar` - Archive file or get file from archive

`dd` - Copy and convert data at the byte level

<a id="2"></a>

## 2. File Content Processing

[Back to Top](#top)

> Examine, edit and process file contents.

`cat` - Output file contents

`less` - Output file contents by pages

`more` - Output file contents by pages

`head` - Output starting of the file

`tail` - Output ending of the file

`nano` - Text editor

`vim` - Text editor

`vi` - Text editor (linked to `vim` in some of the distributions)

`micro` - Text editor

`sed` - Streaming text processing

`awk` - Text analyzing and processing

`cut` - Get part of text

`sort` - Sort

`uniq` - Remove duplicates

`wc` - Analyze text data

`tr` - Character transforming

<a id="3"></a>

## 3. User and Permission Management

[Back to Top](#top)

> User, group and file permission management.

`whoami` - Output current user

`id` - Output user identity informations

`who` - Output current logged in user

`useradd` - Create user

`usermod` - Modify user

`userdel` - Delete user

`passwd` - Change password

`groupadd` - Create user group

`chmod` - Change permission

`chown` - Change owner user

`chgrp` - Chnage owner group

`sudo` - Run command with root superuser

`su` - Change user

`umask` - Control the new created file's default permission, **permission = requested & ~umask**

<a id="4"></a>

## 4. System Information and Monitoring

[Back to Top](#top)

> Examine system hardware, kernel, resources usage.

`date` - Show current time

`uname` - Kernel information

`hostname` - Host name information

`uptime` - System running time

`free` - Memory using status

`top` - Process and resources monitoring

`htop` - Interactive process and resources monitoring

`btop` - Interactive process and resources monitoring

`lscpu` - CPU information

`lsblk` - Block device information

`lspci` - PCI device information

`lsusb` - USb device information

`df` - Filesystem space information

`du` - Directory storage space usage information

`dmesg` - Kernel notifications

`lsb_release` - Distribution and version information

`lsdev` - Device resources allocation information

`udevadm` - Inspect and manage udev devices and rules

`vmstat` - Virtual memory and system performance statistics

`lsipc` - IPC resources information

`lsns` - Linux namespace information

`iostat` - CPU and storage I/O statistics

`mpstat` - CPU utilization statistics

### Kernel Modules

`modprobe` - Load or remove kernel modules and handle dependencies

`insmod` - Insert a kernel module

`rmmod` - Remove a kernel module

`depmod` - Generate kernel module dependency information

`modinfo` - Display kernel module information

<a id="5"></a>

## 5. Process Management

[Back to Top](#top)

> Manage running processes.

`ps` - Examine processes

`top` - Process and resources monitoring

`pgrep` - Find process by process name

`pidof` - Get process PID

`kill` - Send signal to process

`killall` - Send signal by process

`nice` - Set process priority

`renice` - Change process priority

`jobs` - Examine shell processes

`bg` - Run process in background

`fg` - Run process in foreground

`nohup` - Ignore SIGHUP signal (terminal close, ssh disconnect)

<a id="6"></a>

## 6. Disk and Filesystem

[Back to Top](#top)

> Disk partitioning, filesystem creation and mount.

`fdisk` - Disk partition management for MBR table

`gdisk` - Disk partition management for GPT table

`parted` - Partition management

`mkfs` - Create filesystem (format disk)

`fsck` - Examine filesystem of a disk

`mount` - Mount filesystem

`umount` - Unmount filesystem

`blkid` - Examine block device UUID and type

`findmnt` - Examine mount information

`mkswap` - Create swap partition

`swapon` - Enable swap

`swapoff` - Disable swap

`chattr` - Change file attributes on the filesystem

`debugfs` - Manually view and modify the filesystem structure, such as undeleting a file or extracting a corrupted file

`dumpe2fs` - Display block and superblock group information

`e2label` - Change the label on the filesystem

`resize2fs` - Expand or shrink a filesystem

`tune2fs` - Modify filesystem parameters

`dd` - Copy and convert data at the byte level

### LVM

`pvs` - Display physical volumes

`vgs` - Display volume groups

`lvs` - Display logical volumes

`pvdisplay` - Detailed physical volume information

`vgdisplay` - Detailed volume group information

`lvdisplay` - Detailed logical volume information

`pvcreate` - Create a physical volume

`vgcreate` - Create a volume group

`lvcreate` - Create a logical volume

`lvextend` - Extend a logical volume

### XFS

`xfs_admin` - Display or change filesystem parameters such as the label or UUID assigned

`xfs_db` - Examine and debug an XFS filesystem

`xfs_fsr` - Improve the organization of mounted filesystems

`xfs_info` - Display information about a mounted filesystem, including the block sizes and sector sizes, as well as label and UUID information

`xfs_repair` - Repair corrupted or damaged XFS filesystems

<a id="7"></a>

## 7. Network Management

[Back to Top](#top)

> Network management, connection diagnosis and data transmission.

`ip` - Network port, address and routing management

`ping` - Network connectivity test

`ss` - Socket information

`ip route` - Routing management

`traceroute` - Routing path tracking

`dig` - DNS lookup

`nslookup` - DNS lookup

`curl` - HTTP protocol request

`wget` - Download web file

`ssh` - Remote desktop

`scp` - Remote file duplicate

`rsync` - File sync and backup

`hostnamectl` - Host name management

### Firewall

`ufw` - Ubuntu firewall

`nftables` - Debian firewall

`firewalld` - RHEL firewall

`iptables` - Old Netfiler firewall tool

### Service Discovery (mDNS)

`avahi-browse` - Browse and discover mDNS / DNS-SD services

`avahi-resolve` - Resolve mDNS hostnames to IP address

`avahi-publish` - Publish services or hostnames via mDNS

`avahi-daemon` - Avahi mDNS / DNS-SD daemon

`avahi-resolve-host-name` - Resolve a hostname using Avahi

`avahi-resolve-address` - Resoulve an IP address to a hostname using Avahi

<a id="8"></a>

## 8. Package Management

[Back to Top](#top)

> Install, update, uninstall applications.

### Debian/Ubuntu

`apt`

`dpkg`

### RHEL/Fedora

`dnf`

`rpm`

### Arch Linux/Manjaro

`pacman`

### Others

`snap`

`flatpak`

`pip`

`npm`

<a id="9"></a>

## 9. Shell and Command Interpretation

[Back to Top](#top)

> Shell environemnt, variables, command run and scripts.

`echo` - Output text

`printf` - Formatted output

`export` - Export to environment variable

`env` - Examine environment variable

`set` - Shell variable and options

`alias` - Create command alias

`unalias` - Delete command alias

`type` - Find source file / alias of a command

`which` - Find executable file by command

`command` - Run command

`source` - Run script in current shell

`history` - Examine command history

### Logical Operators

`|` - Pipe

`>` - Redirect to file (overwrite)

`>>` - Redirect to file (append)

`2>` - Redirect stderror output to file

`$()` - Use std output in bracket as text

`$VAR` - Variable expansion

`if` - Conditional statement

`for` - Loop

`while` - Loop

<a id="10"></a>

## 10. Service and Boot Management

[Back to Top](#top)

> System services

`systemctl` - System services management

`journalctl` - Examine system logs

`systemd-analyze` - Analyze boot process

`loginctl` - Login management

`timedatectl` - Time and time zone management

`hostnamectl` - Host name management

`poweroff` - Poweroff the PC

`reboot` - Restart the PC

`shutdown` - Poweroff the PC

`lp` - CUPS printing service

`lpstat` - CUPS printing status

`lpinfo` - CUPS printer infos

`lpadmin` - CUPS administration

`cancel` - CUPS printing cancellation

`cupsctl` - CUPS service management

<a id="11"></a>

## 11. Logging and Troubleshooting

[Back to Top](#top)

> Troubleshooting and system running status analyze.

`journalctl` - Examine systemd logs

`dmesg` - Examine Kernel logs

`logger` - Write system logs

`tail -f` - Real-time logs trace

`strace` - Trace system invokes

`lsof` - List opened files

`fuser` - Examine file or port user

`stat` - Examine file status

`file` - Judge file type

<a id="12"></a>

## 12. Documation and Help

[Back to Top](#top)

> The built-in documentations of Linux.

`man` - Manual page

`info` - GNU info documentations

`help` - Command help built-in in bash

`whatis` - Short command explainations

`apropos` - Search documentations by words

`whereis` - Find related documentations of a command
