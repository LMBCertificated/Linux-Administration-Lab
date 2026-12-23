# Kernel Modules

## 1. What is Kernel Modules

Kernel modules are a important thing in linux Kernel, it **allow** not to compile the whole kernel, even not to reboot, **dynamically** load or unload Kernel functions.

```txt
User Space
    ^
    |
    v
Linux Kernel Space____________________________
|                                             |
|       Core Kernel                           |
|                                             |
|  Kernel Module(USB) Kernel Module(Network)  |
|                                             |
|  Kernel Module(fs)  Kernel Module(GPU)      |
|_____________________________________________|
    ^
    |
    v
Hardware
```

Traditionally, Kernel functions **can** be compiled in Kernel (Built-in), but could also be compiled by independent **Loadable Kernel Module(LKM)**.

For example:

- `ext4`: ext4 filesystem driver
- `i915`: Intel integrated GPU driver
- `e1000e`: Intel Ethernet network card driver
- `nvme`: NVMe storage device driver
- `snd_hda_intel`: Intel HD Audio driver

Those modules can be loaded while system is running.

## 2. Where are Modules Saved

Usually, modules are saved at:

```bash
/lib/modules/$(uname -r)/
```

for example, you are running on 7.0.0-48-generic Kernel

```bash
/lib/modules/7.0.0-48-generic/
```

The folder tree is like this

```txt
/lib/modules/<kernel version>/
|------- kernel/
|       |------- drivers/
|       |       |------- net/
|       |       |------- gpu/
|       |       |------- usb/
|       |       |------- ...
|       |------- fs/
|       |------- sound/
|------- updates/
|------- extra/
|------- modules.alias
|------- modules.dep
|------- modules.dep.bin
|------- modules.symbols
|------- modules.builtin
```

Kernel files usually end with `.ko`.  

`.ko` = Kernel Object

In the modern Linux could also see `.ko.xz`, `.ko.zst` and other compression forms

*Attention*: The version folder must be same with the current kernel version(`uname -r`)

## 3. How to Manage Modules

### 3.1 List Loaded Modules

```bash
lsmod
```

for example:

```txt
Module                  Size            Used by
i915                    4218880         12
snd_hda_intel           65536           3
nvme                    57344           1
```

`lsmod` actually reads `/proc/modules` ([read about proc](../interfaces/proc.md)) and formatted output.

So you can also:

```bash
cat /proc/modules
```

### 3.2 Load Module

```bash
sudo modprobe module_name
```

for example:

```bash
sudo modprobe loop
```

Features of `modprobe`:

- Automatically process module's dependencies
- Find module from `/lib/modules/$(uname -r)`
- Support module's parameter in configure file

This is the best way to daily manages.

There's also a more underlying tool:

```bash
sudo insmod /path/to/module.ko
```

Differences:

|Command|Feature|
|:-|:-|
|`modprobe`|Automatically dependencies|
|`insmod`|Directly plug in the designated module and don't process with dependencies|

### 3.3 Unload Module

```bash
sudo modprobe -r module_name
```

or

```bash
sudo rmmod module_name
```

Differences is similar to load:

- `modprobe -r` processes with dependencies
- `rmmod` just remove the module

*Attention*: Modules in use usually can't be unloaded directly

### 3.4 See Module Info

```bash
modinfo i915
```

Can see:

- Module author
- License
- Description
- Parameters
- Dependencies
- Module file path

If only wanted to see parameters:

```bash
modinfo -p i915
```

### 3.5 Installing New Modules

```bash
sudo install -m 644 example.ko /lib/modules/$(uname -r)/updates/example.ko
```

*Attention*: Arch Linux and other distributions that use usr-merge, use `/usr/lib/modules/$(uname -r)/updates/`.

*Attention*: Distributions that use GNU coreutils can use `install` command. Other distributions which doesn't use GNU coreutils (e.g. busybox) may have different behavior.

and update module dependencies:

```bash
sudo depmod -a
```

Verify installation:

```bash
modinfo example
```

### 3.6 Remove a Module

Unload the module first:

```bash
sudo modprobe -rv example
```

Delete the `.ko` file:

```bash
sudo rm /lib/modules/$(uname -r)/updates/example.ko
```

and update module dependencies:

```bash
sudo depmod -a
```

Verify deletion:

```bash
modinfo example
```

If the module have no other installed backup, should see:

```txt
modinfo: ERROR: Module example not found.
```

## 4. Module Dependencies

This is a very interesting part in Linux modules.

Assumption:

```txt
Module A
|_______ depends on Module B
        |_______ depends on Module C
```

so if you do

```bash

sudo modprobe A
```

Kernel module tools will automatically do the dependencies:

```txt
Load C
   |
   v
Load B
   |
   v
Load A
```

The dependencies are usually saved at:

```bash
/lib/modules/$(uname -r)/modules.dep
```

If the dependencies file is changed, run:

```bash
sudo depmod -a
```

`depmod` will regenerate modules dependencies information

And `modprobe` will use these informations tot load correct dependencies.

## 5. Module Parameters

Modules can accept parameters while load.

For example:

```bash
sudo modprobe module_name parameter=value
```

Check supported parameters by module:

```bash
modinfo -p module_name
```

Check parameters of a loaded module:

```bash
ls /sys/module/module_name/parameters/
```

For Example:

```bash
cat /sys/module/module_name/parameters/some_parameter
```

The exact parameter is depend on the module itself.

## 6. How to Make Module Autoloaded While Boot

Linux provided a configure way:

```bash
/etc/modules-load.d/
```

For example, create:

```bash
sudo nano /etc/modules-load.d/my-modules.conf
```

Write the module that you want, for example:

```conf
loop
```

So the `systemd-modules-load.service` from systemd will load them automatically while boot.

And, if you need a parameter, you can use:

```bash
/etc/modprobe.d/
```

For example:

```bash
sudo nano /etc/modprobe.d/my-module.conf
```

Write:

```conf
options module_name parameter=value
```

*Attention*: You will need `modinfo -p` to check what parameter does it supports.

## 7. Relationship Between Modules and Kernel

There are some important concepts:

|Concept|Meaning|
|:-|:-|
|Built-in|Compiled in Kernel itself, can't be unloaded by `rmmod`|
|Loadable Module|A module that can by load or unload dynamically|
|LKM|Short form of **Loadable Kernel Module**|
|CONFIG_XXX=y|Compile function in Kernel|
|CONFIG_XXX=m|Compile function in a module|
|CONFIG_XXX=n|Don't compile this function|

Also, check current Kernel parameters:

```bash
grep CONFIG_EXT4_FS /boot/config-$(uname -r)
```

May found:

```txt
CONFIG_EXT4_FS=m
```

Which means ext4 is compiled as a LKM.

If found:

```txt
CONFIG_EXT4_FS=y
```

Which means ext4 is compiled in Kernel.

## 8. Recommended Commands to Remember

|Command|Usage|
|:-|:-|
|`lsmod`|Examine loaded modules|
|`modinfo`|Examine module info|
|`modprobe`|Load module|
|`modprobe -r`|Unload module|
|`insmod`|Load module directly|
|`rmmod`|Unload module directly|
|`depmod`|Generate dependencies info|
|`modprobe -c`|Examine `modprobe` parameters|
|`uname -r`|Examine current running Kernel version|
|`dmesg`|Examine Kernel logs|
|`ls /sys/module/`|Examine Kernel-related info|