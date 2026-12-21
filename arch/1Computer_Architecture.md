# Computer Architecture

## 1. What Is Computer Architecture?

Computer architecture studies how a computer system is organized and how
its different parts work together. It covers the processor, memory,
input and output devices, and the connections between them.

In simple terms, computer architecture answers questions such as:

-   What are the main parts of a computer?
-   How does a processor execute a program?
-   Where are instructions and data stored?
-   How does the processor exchange data with memory and external
    devices?
-   How can performance, cost, and power consumption be balanced?

Computer architecture is closely related to computer organization.
Architecture focuses more on the features and rules visible to software,
such as the instruction set. Computer organization focuses more on the
hardware components and implementation used to provide those features.

## 2. Basic Components of a Computer

A general-purpose computer usually includes the following components:

  -----------------------------------------------------------------------
  Component                           Main purpose
  ----------------------------------- -----------------------------------
  CPU (Central Processing Unit)       Executes instructions and performs
                                      computing and control tasks

  Main memory (RAM)                   Temporarily stores programs and
                                      data currently in use

  Storage devices                     Keep the operating system,
                                      programs, and files for long-term
                                      use

  Motherboard                         Connects the processor, memory, and
                                      other devices

  Input devices                       Provide data to the computer, such
                                      as a keyboard and mouse

  Output devices                      Present results, such as a display

  Buses and interfaces                Transfer data and control
                                      information between components
  -----------------------------------------------------------------------

The CPU, memory, and input/output devices are central to a computer's
operation. Programs are usually stored on a storage device. When a
program runs, the operating system loads the required parts into memory,
and the CPU executes its instructions.

## 3. Main Parts of a CPU

The main parts of a CPU include the following:

### 3.1 Control Unit

The control unit manages the instruction execution process. It fetches
instructions, determines what they mean, and controls other parts of the
CPU so that the required operations can be carried out.

### 3.2 Arithmetic Logic Unit

The arithmetic logic unit (ALU) performs arithmetic and logical
operations, such as addition, subtraction, comparisons, and bitwise
operations.

### 3.3 Registers

Registers are small, very fast storage locations inside the CPU. They
temporarily hold instructions, addresses, data, and calculation results.

Common uses of registers include:

-   Holding data currently being processed.
-   Holding the address of the next instruction.
-   Holding calculation results.
-   Storing status information needed while a program runs.

### 3.4 Clock

The CPU clock provides timing signals that coordinate operations inside
the processor. Its frequency is usually measured in GHz.

A higher clock frequency does not necessarily mean that a processor has
better overall performance. Performance also depends on how much work it
can complete per clock cycle, the number of cores, cache, memory speed,
and the characteristics of the software being run.

## 4. Instruction Set Architecture

An instruction set architecture (ISA) is a set of rules that defines the
interface between software and a processor. It specifies which
instructions the processor can execute and how programs can use
registers, memory, and other processor features.

An ISA usually defines:

-   Instruction types and formats.
-   The number and purpose of registers.
-   Data types and data sizes.
-   Memory access rules.
-   How exceptions and interrupts are handled.

Common instruction set architectures include:

-   **x86-64**: Commonly used in desktop computers, laptops, and
    servers.
-   **ARM**: Widely used in smartphones and embedded devices, as well as
    servers and personal computers.
-   **RISC-V**: An open instruction set architecture used in education,
    research, and product development.

Programs built for one ISA usually cannot run directly on a processor
using a different ISA. They need to be compiled for the target
instruction set or run through methods such as emulation or translation.

## 5. The Instruction Execution Process

When a CPU runs a program, it repeatedly processes instructions. A
simplified instruction cycle can be divided into these steps:

1.  **Fetch**: Read the next instruction from memory or cache.
2.  **Decode**: Analyze the instruction to determine which operation is
    required.
3.  **Execute**: Use the appropriate hardware unit to perform the
    operation.
4.  **Memory access**: Read from or write to memory if the instruction
    requires it.
5.  **Write back**: Save the result to a register or memory.

Real processors are more complex. Different instructions may be in
different stages at the same time. A processor may also fetch and
analyze later instructions in advance to improve overall performance.

## 6. The Memory Hierarchy

Computers use several types of storage. They differ in speed, capacity,
and cost.

A typical memory hierarchy, from fastest to slowest, is:

1.  CPU registers
2.  CPU cache
3.  Main memory (RAM)
4.  Solid-state drives (SSDs) or hard disk drives (HDDs)

Storage closer to the CPU is usually faster, but has less capacity and a
higher cost per unit of storage. Storage farther from the CPU usually
has more capacity but is slower to access.

### 6.1 CPU Cache

Cache is used to keep data and instructions that the CPU may need again
soon. This reduces the number of times the CPU has to access main
memory.

Common cache levels include:

-   **L1 cache**: Usually the fastest and smallest level. It is often
    split into instruction and data caches.
-   **L2 cache**: Usually larger than L1, but slower.
-   **L3 cache**: Usually larger still and often shared by multiple CPU
    cores.

Caches take advantage of common patterns in program access:

-   **Temporal locality**: Data accessed recently is likely to be
    accessed again soon.
-   **Spatial locality**: After accessing a memory address, a program
    may soon access nearby addresses.

### 6.2 RAM and Storage Devices

RAM is volatile memory. Its contents are normally lost when power is
turned off. It is mainly used to hold programs and data that are
currently in use.

SSDs and HDDs are long-term storage devices. They retain data without
power, but are generally slower than RAM.

## 7. Buses and Data Transfer

Different parts of a computer need to exchange information. Buses and
other interfaces transfer data, addresses, and control information.

Traditional bus terminology often divides these functions into:

-   **Data bus**: Transfers the actual data.
-   **Address bus**: Identifies the memory or device location being
    accessed.
-   **Control bus**: Carries control signals, such as read/write and
    timing signals.

Modern computers also use point-to-point connections and high-speed
serial interfaces. For example, PCI Express (PCIe) is commonly used to
connect graphics cards, network cards, and NVMe SSDs.

## 8. Multi-Core Processors and Parallel Processing

Modern CPUs usually contain multiple cores. Each core can execute
instructions, allowing multiple tasks or threads to run at the same time
on different cores.

Related concepts include:

-   **Core**: A main processing unit within a processor that can execute
    instructions independently.
-   **Thread**: A sequence of program execution that can be scheduled by
    the operating system.
-   **Parallel processing**: Executing multiple computing tasks at the
    same time.
-   **Multithreading**: Dividing a program's work into multiple
    execution flows.

Adding more cores does not guarantee that every program will run faster.
A program benefits from multiple cores only when its work can be divided
effectively and the cost of coordination is not too high.

## 9. Pipelining and Branch Prediction

### 9.1 Pipelining

Pipelining divides instruction execution into several stages. Different
instructions can occupy different stages at the same time, improving the
processor's overall throughput.

For example, while one instruction is being executed, another may be
decoded and a third may be fetched.

Pipelining does not necessarily make an individual instruction finish
sooner. Its main goal is to increase the number of instructions
completed over a period of time.

### 9.2 Branch Prediction

Programs often contain conditional statements, such as `if` statements.
When a processor encounters a branch instruction, it needs to determine
which instruction should be executed next.

To reduce delays, the CPU predicts the branch outcome based on previous
behavior and may begin processing instructions ahead of time. If the
prediction is wrong, the processor may need to discard some of the work
performed in advance.

## 10. Interrupts and Exceptions

Interrupts and exceptions cause the CPU to temporarily change its normal
instruction flow and handle an event.

-   **Interrupt**: Usually triggered by an external event, such as a
    device request or timer.
-   **Exception**: Usually caused by the instruction currently being
    executed, such as an invalid instruction or a memory access error.

The operating system uses interrupts and exceptions to handle device
requests, program errors, and system services.

## 11. Input/Output Systems

The input/output (I/O) system allows the CPU, memory, and external
devices to exchange data.

Common I/O devices include:

-   Keyboards, mice, and touchscreens.
-   Displays and graphics cards.
-   Network cards and wireless network devices.
-   SSDs, HDDs, and USB storage devices.

Devices can exchange data with the CPU in different ways. Common methods
include programmed I/O, interrupt-driven I/O, and direct memory access
(DMA).

DMA allows a device to transfer data directly to or from memory under
certain conditions, reducing the CPU's workload for moving data.

## 12. Performance Metrics

CPU clock speed alone is not enough to measure computer performance.
Common metrics include:

  -----------------------------------------------------------------------
  Metric                              Meaning
  ----------------------------------- -----------------------------------
  Clock frequency                     The number of CPU clock cycles per
                                      second

  IPC                                 The average number of instructions
                                      completed per clock cycle

  Core count                          The number of cores in a CPU that
                                      can execute instructions
                                      independently

  Cache capacity                      The amount of data the CPU cache
                                      can hold

  Memory bandwidth                    The amount of data memory can
                                      transfer per unit of time

  Latency                             The time required to complete an
                                      operation

  Power consumption                   The amount of electrical power used
                                      while the device is operating
  -----------------------------------------------------------------------

Actual performance depends on the hardware, operating system, software,
and workload. Different tasks place different demands on the CPU,
memory, storage, and graphics processor.

## 13. Common Computer Architecture Types

### 13.1 Von Neumann Architecture

In the Von Neumann architecture, program instructions and data are
stored in the same memory system. The CPU reads instructions using their
addresses and executes them.

This architecture is an important foundation of general-purpose
computers. Because instructions and data share storage and transfer
resources, the system can be limited by memory bandwidth. This
limitation is commonly called the **Von Neumann bottleneck**.

### 13.2 Harvard Architecture

Harvard architecture uses separate storage for instructions and data.
This allows the processor to access instructions and data independently.

Some microcontrollers and digital signal processors use this
architecture, or designs that combine features of both Harvard and Von
Neumann architectures.

### 13.3 Complex and Reduced Instruction Sets

-   **CISC (Complex Instruction Set Computer)**: Uses a larger set of
    instructions, some of which can perform relatively complex
    operations. x86 is a common example.
-   **RISC (Reduced Instruction Set Computer)**: Usually uses simpler
    instructions with more regular formats. ARM and RISC-V are common
    examples.

Modern processors have complex internal designs, so it is not accurate
to say that CISC is always slow or RISC is always fast. Actual
performance depends on the specific processor and the program being run.

## 14. Summary

Computer architecture studies how computer hardware is organized and how
software uses its features. The following topics are especially
important:

1.  The roles of the CPU, memory, storage devices, and I/O devices.
2.  How a CPU executes programs through an instruction set.
3.  The differences between registers, cache, RAM, and storage devices.
4.  How buses and interfaces connect hardware components.
5.  How multiple cores, pipelining, and branch prediction affect
    performance.
6.  How interrupts, exceptions, and DMA support system operation.
7.  The basic characteristics of different instruction sets and
    processor architectures.

Once these fundamentals are understood, it becomes easier to study
operating systems, compilers, device drivers, and hardware performance
analysis.
