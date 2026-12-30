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

## 3. My biggest challenge: keeping the score between rounds

When I first worked on this project, one thing I wanted to get right was making sure the game remembered the score. I wanted to be able to play a round, read the result, and play again without starting over. Revisiting the project after the semester helped me understand why that simple requirement matters so much in kernel programming.

One potential bug I considered was what would happen if the score were stored only in the memory associated with an open device. Every time I use `echo` to make a move or `cat` to read the result, the device gets opened and closed. If the entire score belonged to that individual open instance, closing the device could discard the score before the next round. If I encountered that behavior, I would first check whether reading the device changed the state, then investigate where the score was allocated and when its memory was released.

The important design distinction is that temporary per-open data and shared game state have different lifetimes. The score belongs in shared kernel memory that remains available across separate device accesses, while a mutex helps protect the shared state when multiple processes interact with it. The device file is the interface to that state, not the place where the score is stored as ordinary text.

To verify the actual behavior, I played three rounds in my Debian VM and read the score after each one. The counters accumulated correctly. I also submitted an invalid move and confirmed that it returned an error without changing the score. Finally, I reset the game and confirmed that all counters returned to zero.

What stood out to me was that something as simple as keeping a score can teach you a lot about how Linux manages memory and how applications communicate with the kernel. It helped me understand why managing the lifetime of data is just as important as writing the game logic itself.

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

If I were to build this project again, I would focus more on security, concurrent access, and understanding the kernel before writing the implementation.

- **Device permissions:** The current device allows all local users to read and write to it. I would explore restricting access to an authorized user or group, following the principle of least privilege. This is especially relevant to my interest in cybersecurity.
- **Concurrent access:** I used a mutex to protect shared game state, but I would spend more time testing simultaneous access from multiple processes to verify that scores and results remain consistent. Implementing synchronization and validating it under concurrent workloads are two different things.
- **Development process:** I would spend more time understanding how device files, kernel memory, and file operations work together before implementing the module. Revisiting the project helped me connect the Linux concepts I learned in class to the behavior I could actually observe in the terminal.

This project helped me appreciate that working code is only part of systems development. Understanding its behavior, validating its assumptions, and considering who can access it are equally important.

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
