# /sys/

## 1. What is included in /sys/

|Folder|Content|
|:-|:-|
|`/sys/block/`|Block device information, e.g. SSD, HDD|
|`/sys/bus/`|System bus, e.g. PCI, USB|
|`/sys/class/`|Devices organized by category|
|`/sys/devices/`|Device hierarchy in the Kernel device model|
|`/sys/firmware/`|Firmware information|
|`/sys/fs`|Filesystem-related Kernel interface|
|`/sys/kernel/`|Kernel parameters and status|
|`/sys/module/`|Loaded Kernel module information|
|`/sys/power/`|Power management interface|

## 2. Usage  

**Example 1**

Check CPU info

```bash
ls /sys/devices/system/cpu/
```

Check if CPU is online

```bash
cat /sys/devices/system/cpu/cpu0/online
```

*Attention*: CPU0 usually don't have a online property, because it's boot CPU

**Example 2**

Check PCI devices

```bash
ls /sys/bus/pci/devices/
```

this above can check BDF address of PCI, e.g.

```txt
0000:00:00.0
0000:00:02.0
0000:00:14.0
```

Check a specific PCI device's drive

```bash
readlink /sys/bus/pci/devices/0000:00:02.0/driver
```

**Example 3**

Check USB device

```bash
ls /sys/bus/usb/devices/
```

Can check USB device's topological structure and related property

**Example 4**

Check Kernel modules

```bash
ls /sys/module/
```

it list all of the loaded kernel modules and related property

## 3. Differences between /sys/, /proc/ and /dev/

Those 3 folders could be confused simpley

|Folder|Usage|
|:-|:-|
|`/sys/`|Device modules, drivers, Kernel subsystem interface|
|`/proc/`|Process information, and Kernel status, parameters|
|`/dev/`|Device node, for applications access to devices|

Can be remembered easily:

- `/sys/`: How does firmware and drivers connected together
- `/proc/`: What is the status of Kernel and processes
- `/dev/`: What node does applications access to devices

## 4. Does /sys/ exists on your disk?

**No.**

Could be confirmed by the command following

```bash
findmnt /sys
```

usually see

```txt
TARGET SOURCE FSTYPE
/sys   sysfs  sysfs
```

`sysfs` is a virtual filesystem by Linux Kernel, not a normal file.

So, **ATTENTION**: Some of the files can be written, **DO NOT** modify it with `echo` arbitrarily