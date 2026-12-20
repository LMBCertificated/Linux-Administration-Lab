# /proc/

## 1. What is /proc/

`/proc/` is a folder that doesn't exists on your disk, it is mounted through `procfs`, there are several useful files in the folder that rapidly used for troubleshooting

## 2. Useful Troubleshooting Files

### 2.1 System Status

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/cpuinfo`|CPU information|CPU model, cores|
|`/proc/meminfo`|RAM information|Out-of-memory(OOM), swap, cache|
|`/proc/loadavg`|System load average|System abnormal load|
|`/proc/uptime`|Uptime|System running status|
|`/proc/stat`|CPU, processes|CPU usage, system activities|
|`/proc/version`|Kernel version and encoding information|Kernel version compability|
|`/proc/cmdline`|Current kernel startup variables|Startup setting troubleshooting|
|`/proc/sys/kernel`|Kernel variables|Kernel abnormal act|

**Important**: `/proc/stat`

`/proc/stat` reading guide:

Example:
```txt
cpu  100 20 300 5000 40 10 5 0 0 0
cpu0 25  5  75  1250 10 2  1 0 0 0
cpu1 25  5  75  1250 10 2  1 0 0 0
```

Explain(in order, after cpu*):

|Name|Explaination|
|:-|:-|
|user|user mode time|
|nice|nice user mode time|
|system|kernel mode time|
|idle|idle time|
|iowait|Input/Output(I/O) waiting time|
|irq|Interrupt Queue(IRQs) by hardware time|
|softirq|IRQs by software time|
|steal|Seized time by guest Virtual Machine(VM) time|
|guest|guest VM working time|
|guest_nice|nice guest VM working time|

**Attention**: Above are total time, not percentage, usually need to test twice to get diff

### 2.2 CPU, Interrupt and Scheduling Troubleshooting

**High Priority**

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/interrupts`|Hardware IRQs|IRQs abnormal increase|
|`/proc/softirqs`|Software IRQs|Network soft-interrupt load|
|`/proc/irq/`|IRQs settings|IRQ affinity|
|`/proc/schedstat|Scheduler statics|Scheduling behavior analyzing|
|`/proc/pressure/cpu`|CPU PSI|CPU resources contention|

For example, suspection on too much network interrupts
```bash
watch -n 1 cat /proc/interrupts
```

Watch soft interrupt
```bash
watch -n 1 cat /proc/softirqs
```

### 2.3 Memory Troubleshooting

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/meminfo`|Memory statistics|Out-of-memory (OOM), RAM usage, swap, cache|
|`/proc/vmstat`|Virtual memory statistics|Page faults, memory reclaim, swap activity|
|`/proc/buddyinfo`|Buddy allocator statistics|Memory fragmentation, high-order allocation failures|
|`/proc/pagetypeinfo`|Memory page allocation types|Memory fragmentation, page allocation analysis|
|`/proc/zoneinfo`|Memory zone information|DMA, Normal, Movable zone troubleshooting|
|`/proc/slabinfo`|Kernel slab allocator statistics|Kernel memory usage, slab cache leaks|
|`/proc/pressure/memory`|Memory Pressure Stall Information (PSI)|Memory contention, memory pressure|

**Important**: `/proc/meminfo`

`/proc/meminfo` reading guide:

Example:

```txt
MemTotal:       16384000 kB
MemFree:         1024000 kB
MemAvailable:    8192000 kB
Buffers:          256000 kB
Cached:          4096000 kB
SwapCached:        128000 kB
SwapTotal:       4194304 kB
SwapFree:        4194304 kB
```

Explain:

|Name|Explanation|
|:-|:-|
|MemTotal|Total usable physical RAM|
|MemFree|Completely unused physical RAM|
|MemAvailable|Estimated memory available for new applications without swapping|
|Buffers|Memory used for block device buffers|
|Cached|Memory used for filesystem page cache|
|SwapCached|Memory pages that exist in both RAM and swap|
|SwapTotal|Total configured swap space|
|SwapFree|Currently unused swap space|

**Attention**: `MemAvailable` is generally more useful than `MemFree` when evaluating available memory. Linux uses otherwise unused RAM for caches, so low `MemFree` does not necessarily indicate memory shortage.

---

### 2.4 CPU and Interrupt Troubleshooting

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/interrupts`|Hardware interrupt statistics|IRQ troubleshooting, hardware interrupt distribution|
|`/proc/softirqs`|Software interrupt statistics|Network processing, SoftIRQ load|
|`/proc/irq/`|IRQ configuration|IRQ affinity, interrupt CPU assignment|
|`/proc/schedstat`|CPU scheduler statistics|Scheduling behavior, CPU scheduling analysis|
|`/proc/pressure/cpu`|CPU Pressure Stall Information (PSI)|CPU contention, CPU resource bottlenecks|

**Important**: `/proc/interrupts`

`/proc/interrupts` reading guide:

Example:

```txt
           CPU0       CPU1       CPU2       CPU3
 24:       1000        500        200        300  IR-PCI-MSI  eth0-TxRx-0
```

Explain:

|Name|Explanation|
|:-|:-|
|24|Linux IRQ number|
|CPU0|Number of interrupts handled by CPU0|
|CPU1|Number of interrupts handled by CPU1|
|CPU2|Number of interrupts handled by CPU2|
|CPU3|Number of interrupts handled by CPU3|
|IR-PCI-MSI|Interrupt controller and interrupt type information|
|eth0-TxRx-0|Interrupt source or device queue name|

**Attention**: Interrupt counters are cumulative statistics, not CPU usage percentages. Compare two samples to calculate the interrupt rate.

**Important**: `/proc/softirqs`

Common SoftIRQ types:

|Name|Explanation|
|:-|:-|
|HI|High-priority tasklets|
|TIMER|Timer processing|
|NET_TX|Network packet transmission|
|NET_RX|Network packet reception|
|BLOCK|Block device I/O processing|
|SCHED|Scheduler-related processing|
|RCU|Read-Copy-Update callbacks|

**Attention**: SoftIRQ counters are maintained per CPU. Rapidly increasing `NET_RX` counters may indicate heavy network packet processing, but do not necessarily indicate a problem.

**Important**: IRQ Affinity

Useful commands:

```bash
# Check configured CPU affinity
cat /proc/irq/24/smp_affinity_list

# Check effective CPU affinity
cat /proc/irq/24/effective_affinity_list
```

|File|Explanation|
|:-|:-|
|`smp_affinity_list`|CPUs allowed to handle the IRQ|
|`effective_affinity_list`|CPUs currently effective for handling the IRQ|

---

### 2.5 Process Troubleshooting

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/PID/status`|Process status and resource statistics|Process state, memory usage, thread count|
|`/proc/PID/stat`|Detailed process statistics|CPU time, scheduling state, process activity|
|`/proc/PID/cmdline`|Process command-line arguments|Startup parameter troubleshooting|
|`/proc/PID/environ`|Process environment variables|Environment configuration troubleshooting|
|`/proc/PID/limits`|Process resource limits|File descriptor limits, process limits|
|`/proc/PID/maps`|Process memory mappings|Shared libraries, virtual memory layout|
|`/proc/PID/smaps`|Detailed memory mapping statistics|Memory consumption analysis|
|`/proc/PID/fd/`|Open file descriptors|File descriptor leaks, open files, sockets|
|`/proc/PID/fdinfo/`|File descriptor information|File descriptor state analysis|
|`/proc/PID/wchan`|Kernel wait channel|Process blocking analysis|
|`/proc/PID/stack`|Kernel stack trace|Kernel-space blocking and debugging|

**Important**: `/proc/PID/status`

Example:

```txt
Name:   nginx
State:  S (sleeping)
Pid:    1234
PPid:   1
Threads: 8
VmPeak:  204800 kB
VmSize:  153600 kB
VmRSS:    51200 kB
```

Explain:

|Name|Explanation|
|:-|:-|
|Name|Process name|
|State|Current process state|
|Pid|Process ID|
|PPid|Parent process ID|
|Threads|Number of threads|
|VmPeak|Peak virtual memory usage|
|VmSize|Current virtual memory size|
|VmRSS|Resident Set Size, physical memory currently resident|

**Attention**: `VmSize` represents virtual address space, while `VmRSS` represents resident physical memory. They are not interchangeable.

**Important**: `/proc/PID/limits`

Useful command:

```bash
cat /proc/1234/limits
```

Example:

```txt
Limit                     Soft Limit   Hard Limit
Max open files            1024         524288
Max processes             4096         4096
Max stack size            8388608      unlimited
```

Common troubleshooting scenarios:

|Problem|Relevant Limit|
|:-|:-|
|Too many open files|Max open files|
|Cannot create more processes|Max processes|
|Stack allocation problems|Max stack size|
|Memory locking failures|Max locked memory|

**Attention**: `/proc/PID/fd/` contains symbolic links to open file descriptors. These may represent regular files, sockets, pipes, or other kernel objects.

---

### 2.6 Network Troubleshooting

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/net/dev`|Network interface statistics|Packet loss, interface errors, network traffic|
|`/proc/net/route`|IPv4 routing table|IPv4 routing troubleshooting|
|`/proc/net/arp`|ARP cache|IPv4 neighbor resolution|
|`/proc/net/tcp`|TCP socket information|TCP connection troubleshooting|
|`/proc/net/udp`|UDP socket information|UDP socket troubleshooting|
|`/proc/net/snmp`|SNMP network protocol statistics|TCP/IP errors, retransmissions|
|`/proc/net/netstat`|Extended network statistics|TCP retransmissions, queue overflows|
|`/proc/net/sockstat`|Socket resource statistics|Socket exhaustion, network resource usage|

**Important**: `/proc/net/dev`

Example:

```txt
Inter-| Receive | Transmit
 face |bytes packets errs drop fifo frame compressed multicast|bytes packets errs drop fifo colls carrier compressed
  eth0: 100000 1000 0 5 0 0 0 0 200000 2000 0 0 0 0 0 0
```

Explain:

|Name|Explanation|
|:-|:-|
|bytes|Total received or transmitted bytes|
|packets|Total received or transmitted packets|
|errs|Receive or transmit errors|
|drop|Dropped packets|
|fifo|FIFO buffer errors|
|frame|Frame alignment errors|
|compressed|Compressed packets|
|multicast|Multicast packets|
|colls|Collisions|
|carrier|Carrier-related errors|

**Attention**: RX and TX statistics are separate. Increasing `drop` counters should be investigated together with driver statistics, interface configuration, and packet capture.

Useful commands:

```bash
cat /proc/net/dev
ip -s link
ethtool -S eth0
```

**Important**: `/proc/net/snmp` and `/proc/net/netstat`

Useful commands:

```bash
cat /proc/net/snmp
cat /proc/net/netstat
```

Important TCP statistics:

|Name|Explanation|
|:-|:-|
|RetransSegs|Number of TCP segments retransmitted|
|InErrs|Input errors|
|ListenOverflows|Listen queue overflow events|
|ListenDrops|Listen queue drop events|

**Attention**: These are cumulative counters. Compare samples over time rather than relying on a single value.

---

### 2.7 Disk and I/O Troubleshooting

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/diskstats`|Block device I/O statistics|Disk latency, throughput, I/O activity|
|`/proc/partitions`|Block device and partition information|Disk and partition identification|
|`/proc/mounts`|Current mount information|Mount troubleshooting|
|`/proc/filesystems`|Supported filesystem types|Filesystem support troubleshooting|
|`/proc/pressure/io`|I/O Pressure Stall Information (PSI)|I/O contention, storage bottlenecks|

**Important**: `/proc/diskstats`

Useful command:

```bash
cat /proc/diskstats
```

Common fields:

|Field|Explanation|
|:-|:-|
|Reads completed|Number of completed read requests|
|Reads merged|Number of merged read requests|
|Sectors read|Number of sectors read|
|Time reading|Time spent reading|
|Writes completed|Number of completed write requests|
|Writes merged|Number of merged write requests|
|Sectors written|Number of sectors written|
|Time writing|Time spent writing|
|I/Os in progress|Number of currently active I/O requests|
|I/O time|Time spent doing I/O|
|Weighted I/O time|Weighted time spent doing I/O|

**Attention**: `/proc/diskstats` contains cumulative counters. For convenient real-time analysis, use:

```bash
iostat -xz 1
```

---

### 2.8 Kernel and Driver Troubleshooting

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/modules`|Loaded kernel modules|Driver loading, module conflicts|
|`/proc/devices`|Registered character and block devices|Device registration troubleshooting|
|`/proc/iomem`|Physical memory resource map|Hardware resource allocation|
|`/proc/ioports`|I/O port resource map|Legacy hardware I/O troubleshooting|
|`/proc/kallsyms`|Kernel symbol information|Kernel debugging, symbol analysis|
|`/proc/keys`|Kernel keyring information|Kernel key management troubleshooting|
|`/proc/sys/`|Runtime kernel parameters|Kernel behavior configuration|

Useful commands:

```bash
# Loaded modules
cat /proc/modules

# Registered devices
cat /proc/devices

# Physical memory resource map
cat /proc/iomem

# I/O port resource map
cat /proc/ioports
```

For kernel and driver error investigation:

```bash
dmesg -T | tail -100

journalctl -k -p warning
```

**Attention**: Some interfaces, such as `/proc/kallsyms`, `/proc/keys`, and `/proc/iomem`, may restrict information depending on system permissions and security settings.

---

### 2.9 Pressure Stall Information (PSI)

|File|Content|Used Environments|
|:-|:-|:-|
|`/proc/pressure/cpu`|CPU pressure statistics|CPU resource contention|
|`/proc/pressure/memory`|Memory pressure statistics|Memory contention, reclaim stalls|
|`/proc/pressure/io`|I/O pressure statistics|Storage contention, I/O stalls|

**Important**: PSI

Example:

```txt
some avg10=0.50 avg60=0.30 avg300=0.20 total=100000
full avg10=0.10 avg60=0.05 avg300=0.02 total=20000
```

Explain:

|Name|Explanation|
|:-|:-|
|some|At least one task is stalled due to resource contention|
|full|All non-idle tasks in the measured workload are stalled simultaneously|
|avg10|Average stall percentage over the last 10 seconds|
|avg60|Average stall percentage over the last 60 seconds|
|avg300|Average stall percentage over the last 300 seconds|
|total|Cumulative stall time, in microseconds|

**Attention**: PSI measures time lost due to resource contention, not resource utilization. A high CPU utilization does not necessarily mean high CPU pressure.

---

### 2.10 `/proc` and `/sys` Comparison

|Feature|`/proc`|`/sys`|
|:-|:-|:-|
|Filesystem type|procfs|sysfs|
|Main purpose|Process and kernel runtime information|Device model, drivers, and hardware attributes|
|Typical interface|`/proc/interrupts`|`/sys/bus/pci/`|
|Common usage|Kernel statistics and process inspection|Device configuration and hardware inspection|

**Example**: PCIe Network Card IRQ Troubleshooting

```bash
# 1. Check interrupt statistics
cat /proc/interrupts

# 2. Identify PCI devices and drivers
lspci -nnk

# 3. Find the device's MSI IRQ numbers
ls /sys/bus/pci/devices/0000:00:1f.6/msi_irqs/

# 4. Check effective IRQ CPU affinity
cat /proc/irq/24/effective_affinity_list
```

**Attention**: Replace the PCI address and IRQ number with the actual values from your system. `/proc` provides runtime statistics, while `/sys` exposes device-model information and attributes.