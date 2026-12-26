# GRUB2

`GRUB2` (GRand Unified Bootloader 2) is a wisely used open-source bootloader for Linux, for initalize bootstrap while computer start up.

It suppors multi-system bootstrapping (e.g. Linux and Windows), multiple filesystem and UEFI / BIOS boot modee.

In Linux systems, GRUB2 is usually used for load Linux Kernel and initramfs, and give control to Kernel.

## Usage Guide for GRUB2

Installing GRUB2:

Unlike with GRUB Legacy, you don't need to install a GRUB2, all you need is execute `grub2-mkconfig` as root to rebuild the main installation file.

```bash
sudo grub2-mkconfig > /boot/grub2/grub.cfg
```

This command reads `/etc/grub.d/` and generate `grub.cfg`, so everytime after you changed `/etc/grub.d/`, you'll need to run this again to make effect.

## Interacting in GRUB2

In the GRUB2 page, you'll see a window, listing all of the systems that GRUB2 have found. There are some useful keyboard shortcuts:

- Up / Down Key: Choose between different operating systems.
- Enter / Right Key: Choose the highlighted option.
- C: Starts the GRUB command line interface
- E: Enters editing mode for currently selected menu option.
- P: Use entry password, if required.

In the editor mode (E), there are also several keyboard shortcuts:

- Arrow: Highlight the entry line to modify
- Enter: Add a new line.
- Escape: Discard any changes and return to menu.
- Ctrl-C / F2: Start the GRUB command-line interface.
- Ctrl-X / F10: Boot system with edited entry.

## Editing the Boot Parameters

After you are in editor mode (E), besides editing a GRUB configuration on the fly from its boot menu, you can provide options to the Linux kernel, this is very useful in troubleshooting problems.

To add the parameters, you'll need to find the line starting with linux*, go to the end of line, add a space, and you can add parameters.

Useful parameters:

|Parameter|Description|
|:-|:-|
|`console=`|Set the console device|
|`debug`|Enable Kernel debugging|
|`init=`|Execute the specified program, such as a Bash shell instead of `/sbin/init`|
|`initrd=`|Change the location of the initial RAM filesystem|
|`mem`|Set the total amount of available system memory|
|`ro`|Mount root filesystem as read-only|
|`root=`|Change the root filesystem|
|`rootflags=`|Set root filesystem’s mount options|
|`rw`|Mount root filesystem as read-write|
|`selinux`|Disable SELinux at boot time|
|`single`, `Single, 1`, or `S`|Boot a SysVinit system to single-user mode|
|`systemd.unit=`|Boot a systemd system to specified target|

There is a complete list at [kernel.org](https://www.kernel.org) if you would like to look at: [Kernel Parameters Documentation](https://www.kernel.org/doc/Documentation/admin-guide/kernel-parameters.txt.)