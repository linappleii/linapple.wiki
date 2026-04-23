# Architecture Overview

LinApple is built on a four-tier architecture designed for maximum portability and modularity. This structure separates the "physical world" of host systems from the "virtual world" of the Apple II hardware, ensuring that the core emulation can run identically across diverse platforms (SDL3, Qt, Headless).

> **Note on ABI Stability**: All LinApple Application Binary Interfaces (Core API, Peripheral ABI, and Disk Format ABI) are currently in **Alpha (Version 0)**. These interfaces are subject to change as the project evolves. Backwards compatibility will be guaranteed only after a future date when the ABIs are officially locked down (planned for Version 1.0 / LinApple 4.0).

## The Four Tiers

- **[[Architecture: Tier 1 - User (I/O)|Architecture-Tier-1-User-IO]]**: The **User Interface**. This layer manages the host-side representations of physical media (virtual disk images) and user inputs (keyboard, mouse, joystick), and presents the final emulated visual and auditory output.
- **[[Architecture: Tier 2 - Frontend|Architecture-Tier-2-Frontend]]**: The **Host-to-Core Adapter**. Translates host-specific events (e.g., SDL3 events) into abstract LinApple events and drives the main loop at the correct frequency.
- **[[Architecture: Tier 3 - Logic|Architecture-Tier-3-Logic]]**: The **Core Bridge**. A platform-agnostic layer that manages the lifecycle of the emulator, coordinates peripheral slot access, and provides a stable C-compatible API.
- **[[Architecture: Tier 4 - Hardware|Architecture-Tier-4-Hardware]]**: The **Virtual Hardware**. Precise emulation of the 6502 CPU, memory bank-switching, and individual peripheral components (Disk II, Mockingboard, etc.) that treat virtual media as physical tracks and sectors.

## Communication Principles

### 1. From Virtual Media to Physical Emulation

LinApple treats host files as serialized representations of physical media (like 5.25" floppy disks). Tier 1 handles the selection of these files, and the following layers "pass them down" until Tier 4 emulates them as magnetic media passing under a virtual drive head.

### 2. Strict Downward Control (Commands)

Communication flows downward via direct function calls. A frontend calls `Linapple_RunFrame()`, which calls `CpuExecute()`, which in turn performs memory reads/writes. This hierarchy ensures that the higher levels always drive the state transitions of the lower levels.

### 3. Agnostic Upward Feedback (Callbacks)

Lower levels (Hardware/Core) are forbidden from knowing about higher levels. To provide feedback (e.g., "draw this frame" or "play this sound"), they use **registered callbacks**. The Frontend provides the implementation, and the Core simply executes the function pointer.

### 4. Modular Slot Isolation

All hardware components—including built-in motherboard components like the speaker—are treated as **peripherals** that communicate via a standardized ABI (`Peripheral_t`). This allows for absolute isolation and easy testing of individual components.

---

## Specialized Subsystems

- **[[Architecture: The Integrated Debugger|Architecture-Debugger]]**: A comprehensive assembly-level debugger integrated directly into the execution loop for cycle-accurate analysis.
- **[[Architecture: Font & Character Set System|Architecture-Fonts]]**: How LinApple manages both emulated character ROMs and its own internal UI fonts.

---
[Home](Home) | **Next: [Tier 1 - User (I/O)](Architecture-Tier-1-User-IO)**
