# Rock-Paper-Scissors Linux Kernel Module

How can a user-space program interact with a game running inside the Linux kernel?

I built a loadable Linux kernel module in C as part of CMSC 421 (Operating Systems) at UMBC. Rather than implementing the game as a regular application, I used it to explore how a character device allows user-space programs to communicate with kernel-space functionality.

**Environment:** C · Linux 5.15 · Debian · QEMU · Git

## 1. What I built

The module exposes a character device at `/dev/rps`, providing an interface through which a user-space program can interact with a rock-paper-scissors game. This project let me explore kernel module lifecycle, device file operations, memory management and synchronization in a real Linux environment.

## 2. Architecture and design

The device file is the boundary between user space and kernel space. A user-space application accesses the device using ordinary file operations, and Linux routes the requests to the corresponding operations registered by the module. The application does not directly access kernel memory.

```mermaid
flowchart TB
    subgraph U["User space"]
        A["User-space application"]
    end
    subgraph K["Kernel space"]
        B["Linux device interface"]
        C["RPS kernel module"]
        D["Game state and synchronization"]
    end
    A <-->|"File operations via /dev/rps"| B
    B <--> C
    C <--> D
```

*Conceptual architecture: the character device connects the application to the module while keeping the game state within kernel space.*

The design also introduced several important operating systems considerations:

- **Device interface:** Registering a character device allows applications to use a familiar file-based interface to communicate with kernel functionality.
- **Memory lifetime:** Allocating state associated with an open device and releasing it when the device is closed helps manage the lifetime of kernel memory.
- **Synchronization:** A mutex protects shared game state from overlapping access. This matters because multiple processes can interact with a device concurrently.
- **Module lifecycle:** Loading and unloading the module requires attention to registration and cleanup of kernel resources.

## 3. The hardest bug

*Draft pending: document a real debugging experience, what went wrong, how I investigated it, and how I verified the fix.*

## 4. Show it working

*Draft pending: add a demonstration of loading the module, verifying the device, interacting with it from user space, and unloading the module. Include actual terminal output or screenshots with identifying information removed.*

## 5. A closer look at the implementation

This portfolio uses a high-level architecture explanation rather than publishing the project implementation.

## 6. What I would do differently

*Draft pending: reflect on improvements informed by my actual experience developing and testing the module.*

## 7. Technical skills

- C programming
- Linux kernel modules and character devices
- User-space and kernel-space communication
- Kernel memory management
- Mutex-based synchronization
- Linux, Debian, and QEMU
- Git and GitHub

---

Complete source code is maintained in a private academic repository. Private review may be arranged upon request, subject to course policy.
