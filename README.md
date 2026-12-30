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

## 3. The hardest challenge: preserving game state

One of the challenges I focused on was making sure the game remembered its score between rounds. I wanted a player to be able to make a move, read the result from `/dev/rps`, and continue playing without losing the accumulated score. The score should only be cleared when the game is explicitly reset.

This required me to think about the difference between an ordinary file and a character device. The device file provides an interface to the module; the actual game state is maintained in kernel memory, not stored as text in a regular file. The state needs to remain available independently of individual reads and writes, while synchronization protects shared data from concurrent access.

I verified the behavior in my Debian virtual machine. When I submitted rock and the computer chose scissors, the result showed a win and the win count increased to one. I also tested an invalid move (`lizard`) and confirmed that it returned an invalid-argument error without changing the score. Finally, I reset the game and verified that both the previous round's results and accumulated scores returned to their initial values.

This taught me that correctness is not just about calculating the result of a single round. It is also about maintaining consistent state as different operations interact with the same kernel device, including handling invalid input without changing valid data.

## 4. Show it working

**[Watch the 61-second terminal demonstration](./rps-kernel-module-demo.mp4)**

Recorded in my Debian virtual machine, the demonstration follows the module from initialization to cleanup:

| Time | Demonstration |
| --- | --- |
| 0:00–0:26 | Load the module and verify that it is listed and that `/dev/rps` exists. |
| 0:26–0:41 | Read the initial state, play three rounds, and observe the cumulative score. |
| 0:41–0:52 | Submit an invalid move, verify the error and unchanged score, then reset the game. |
| 0:52–1:01 | Unload the module and confirm that the device is no longer available. |

The invalid-input test demonstrates that a rejected write does not alter the existing game state. The final check confirms that unloading the module removes its device interface.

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
