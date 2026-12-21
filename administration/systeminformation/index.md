# System Information

## 1. System & Hardware Information

|Command|Administration Usage|Troubleshooting Usage|
|:-|:-|:-|
|`uname`|Check Kernel version and arch|Check if the kernel version is relyable with error or drive compability|
|`hostnamectl`|Manager hostname, system PC information|Check if hostname is abnormal|
|`lsb_release`|Check distribution and version|Judge software compability problem|
|`lscpu`|List CPU arch, cores and model|Examine CPU topology, virtualization support and abnormal parameters|
|`lshw`|Get full devices list|Check if device is identified correctly|
|`lspci`|List PCI/PCIe devices|Check if a pci device missing or drive abnormal bind|
|`lsusb`|List USB devices|Check if a usb is identified correctly|
|`dmidecode`|Get BIOS, motherboard, RAM... hardware information|Check BIOS information, hardware specification and firmware parameter|
|`lsdev`|Check system modules and it's resources allocation|Support checking device resources allocation problem|

## 2. Device & Storage Management

|Command|Administration Usage|Troubleshooting Usage|
|:-|:-|:-|
|`lsblk`|List block devices, partitions and storage topology|Check if disks are detected correctly and partitions exist|
|`blkid`|Check filesystem types, UUIDs and labels|Check filesystem identifiers and diagnose mount configuration problems|
|`udevadm`|Manage and inspect udev rules, device attributes and events|Diagnose missing device nodes and ineffective device rules|
|`fdisk`|Create, delete and modify disk partitions|Inspect partition tables and diagnose partition layout problems|
|`findmnt`|Inspect mounted filesystems and mount configurations|Diagnose mount failures and incorrect mount options|
|`df`|Check filesystem disk space usage|Diagnose insufficient disk space|
|`ls -l`|Inspect file permissions, ownership and directory contents|Diagnose permission problems, missing files and incorrect paths|

## 3. Kernel & Memory Information

|Command|Administration Usage|Troubleshooting Usage|
|:-|:-|:-|
|`lsmod`|List currently loaded kernel modules|Check if required driver modules are loaded|
|`lsmem`|Inspect memory blocks and their online/offline status|Diagnose memory hotplug and memory block status problems|
|`free`|Monitor RAM and Swap usage|Diagnose memory pressure and abnormal Swap usage|
|`vmstat`|Monitor memory, processes, CPU and I/O statistics|Analyze memory pressure, CPU waiting and system performance problems|
|`dmesg`|Inspect kernel messages and hardware initialization information|Diagnose driver, hardware and kernel errors|
|`lsipc`|Inspect IPC resources and their usage|Diagnose shared memory, message queue and other IPC resource problems|
|`lsns`|Inspect Linux namespace resources|Diagnose namespace isolation problems in containers|

## 4. Performance & Resource Monitoring

|Command|Administration Usage|Troubleshooting Usage|
|:-|:-|:-|
|`iostat`|Monitor CPU and storage I/O performance|Identify disk I/O latency and throughput bottlenecks|
|`mpstat`|Monitor CPU utilization across individual cores|Identify abnormal CPU utilization and uneven core workloads|