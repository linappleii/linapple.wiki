# Architecture: Tier 3 - Logic (Core Bridge)

The **Core Bridge** provides the stable API (`LinAppleCore.h`) for the LinApple emulator. It acts as the platform-agnostic orchestrator, linking the low-level hardware (Tier 4) with the frontends (Tier 2).

## Section Overview

Tier 3 encapsulates the "Brain" of the emulator, managing several complex subsystems:

1. **Lifecycle Coordination:** Controlled startup/shutdown of CPU, Video, Memory, and Peripherals.
2. **API Surface:** A C-compatible API that simplifies the core for any frontend developer.
3. **Slot Management:** Managing the allocation of slot-based peripherals and internal components.
4. **Cross-Component Orchestration:** Handling behavior like "Turbo" mode, keyboard repeat logic, and VBlank signals.

## Detailed Information

### `LinAppleCore.h` ABI

The Core is designed to be usable by frontends written in different languages (C, C++, Rust, etc.). Its functions follow standard C calling conventions:

- `Linapple_Init()`: Prepares the entire virtual hardware environment.
- `Linapple_RunFrame(cycles)`: The main entry point. It calls `CpuExecute()`, followed by `Peripheral_Manager_Think()`, and updates the video state.
- `Linapple_LoadProgram()`: Attempts to load a file directly into memory, probing its contents to set the correct PC.

### Peripheral Manager (The Core of the Bridge)

The Peripheral Manager (`src/core/Peripheral.cpp`) is responsible for routing all hardware-related requests.

- **`Peripheral_Register`**: Binds a `Peripheral_t` struct to a specific slot (0-7).
- **`Peripheral_Command`**: A **thread-safe** command queue. This allows a frontend to send commands (e.g., "Insert Disk") even if the emulation thread is busy running the CPU.
- **`Peripheral_Manager_Think`**: Drains the command queue and then calls the `think()` function of every active peripheral, passing the number of elapsed cycles.

### Full-Speed/Turbo Logic

The Core Bridge monitors peripheral activity. If a disk is spinning (`Peripheral_IsAnyActive()`) and the system doesn't need audio/video precision, the core engages "Turbo" mode, executing multiple frames per host refresh to speed up disk loading.

---
**[Back: Event Handling](Architecture-Tier-2-Event-Handling-Deep-Dive)** | **Next: [Core API](Architecture-Tier-3-Core-API)**
