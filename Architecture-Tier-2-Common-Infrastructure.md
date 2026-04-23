# Architecture: Tier 2 - Common Infrastructure

LinApple provides a robust shared infrastructure in `src/frontends/common/` to handle frontend-agnostic application logic. This ensures that new frontends (e.g., Qt, GTK) can be built rapidly without re-implementing system paths, CLI parsing, or lifecycle orchestration.

## Key Subsystems

### `AppController` (Orchestration)

The `AppController` is the high-level manager for the application lifecycle. It encapsulates the sequence of events required to bring the emulator into a running state.

- **`AppController_Initialize`**:
    1. **Path Resolution:** Calls `AppEnv_ResolvePaths` to locate ROMs, icons, and configuration files across standard Linux paths (e.g., XDG directories).
    2. **Core Bridge Startup:** Executes `Linapple_Init` to prepare the virtual hardware.
    3. **Hardware Configuration:** Applies settings for Apple II type (][+, //e, Enhanced), memory size, and PAL/NTSC mode.
    4. **Peripheral Registration:** Initializes the `Peripheral_Manager` and calls `Linapple_RegisterPeripherals()` to populate the virtual slots.
- **`AppController_LoadInitialMedia`**: Probes paths provided via CLI (`--d1`, etc.). If a path is a disk image, it sends a `DISK_CMD_INSERT` via `Peripheral_Command`. If it's a raw program, it uses `Linapple_LoadProgram`.
- **`AppController_HandleDiagnosticCommands`**: Intercepts flags like `--list-hardware` or `--cpu-test` before the UI is fully initialized.

### `AppConfig` & `AppArgs` (Configuration)

The `AppConfig` struct is the single source of truth for the application's configuration state.

- **`AppArgs_Parse`**: A frontend-agnostic command-line parser that populates `AppConfig`.
- **Registry Integration:** Values are persisted using a key-value registry (`src/core/Registry.cpp`), which maps to `linapple.conf`.

### `FileBrowser` (Media Probing)

A common utility for scanning and filtering Apple II media.

- **Supported Extensions:** `.dsk`, `.nib`, `.woz`, `.2mg`, `.po`, `.do`, `.apl`, `.prg`.
- **Probing Logic:** Analyzes file headers to distinguish between ProDOS and DOS 3.3 images.

---
**[Back: Tier 2 Overview](Architecture-Tier-2-Frontend)** | **Next: [Event Handling](Architecture-Tier-2-Event-Handling-Deep-Dive)**
