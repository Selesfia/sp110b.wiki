# Operating System

is system software that manages computer hardware, software resources, and provides common services for computer programs.

## Types of Operating Systems

> Single-tasking and multi-tasking
A single-tasking system can only run one program at a time, while a multi-tasking operating system allows more than one program to be running concurrently. This is achieved by time-sharing, where the available processor time is divided between multiple processes.

> Single and multi-user
Single-user operating systems have no facilities to distinguish users but may allow multiple programs to run in tandem. A multi-user operating system extends the basic concept of multi-tasking with facilities that identify processes and resources, such as disk space, belonging to multiple users, and the system permits multiple users to interact with the system at the same time.

> Distributed
A distributed operating system manages a group of distinct, networked computers and makes them appear to be a single computer, as all computations are distributed (divided amongst the constituent computers).

## Components

> Kernel
A kernel connects the application software to the hardware of a computer. It manages memory access for programs in the RAM, it determines which programs get access to which hardware resources, it sets up or resets the CPU's operating states for optimal operation at all times, and it organizes the data for long-term non-volatile storage with file systems on such media as disks, tapes, flash memory, etc.

> Program execution
The operating system provides an interface between an application program and the computer hardware, so that an application program can interact with the hardware only by obeying rules and procedures programmed into the operating system. 

> Interrupts
An interrupt (also known as abort), [exception](https://en.wikipedia.org/wiki/Exception_handling), fault, signal and trap provides an efficient way for most operating systems to react to the environment. The architecture and operating system must:

- transfer control to an interrupt service routine.
- save the state of the currently running process.
- restore the state after the interrupt is serviced.

Reference :
> https://en.wikipedia.org/wiki/Operating_system