# Architecture: Tier 4 - Peripheral ABI

The Peripheral ABI is the primary mechanism for adding hardware to LinApple. It is a stable, C-style interface that allows components to be modular and decoupled from the rest of the system.

> **Note on Alpha Status**: The Peripheral ABI is currently in **Alpha (Version 0)**. It is subject to change until a future date when it will be locked down, at which point backwards compatibility will be guaranteed going forward (planned for Version 1.0 / LinApple 4.0).

## The Peripheral Struct: `Peripheral_t`

Every hardware component must provide a `Peripheral_t` descriptor.

- **`abi_version`**: Must match `LINAPPLE_ABI_VERSION` (currently 0) for compatibility.
- **`init`**: Called during registration. Receives a `HostInterface_t` to interact with the core.
- **`reset`**: Resets the peripheral to its startup state (e.g., when Ctrl+Reset is pressed).
- **`think(cycles)`**: Advanced clock-accurate processing. Peripherals calculate state changes based on elapsed cycles.
- **`command` / `query`**: Generic, data-agnostic communication channels for frontend interaction.
- **`save_state` / `load_state`**: State persistence hooks for snapshots.

## The Host Interface: `HostInterface_t`

The host provides a suite of services to the peripheral, shielding it from global state and hardware details.

- **`RegisterIO`**: Map handlers into the $C000-$C0FF memory range.
- **`RegisterCxROM`**: Map a 256-byte ROM into the $C100-$C7FF slot-ROM range.
- **`RegisterExpansionROM`**: Map a larger ROM image (up to 2KB) into the $C800-$CFFF range.
- **`AudioPushSamples`**: Push raw PCM samples to the system audio stream.
- **`NotifyActivityChanged`**: Alert the core bridge that the peripheral is performing work (e.g., "Disk 1 Motor ON"). This is used to engage/disengage Turbo mode.
- **`GetConfig` / `SetConfig`**: Thread-safe access to the LinApple configuration registry.

## Memory Mapping Details

Peripherals map themselves into the Apple II memory space via `RegisterIO`.

- **Slot I/O:** Registers read/write handlers for the 16-byte block at `$C080 + (slot << 4)`.
- **Slot ROM:** Registers handlers for the 256-byte page at `$Cn00` (where `n = slot`).
- **Direct I/O:** Certain peripherals (like the **Speaker** at `$C030`) register for a single address via `RegisterDirectIO`.

## Examples: `Disk II` Command Interface

The Disk II peripheral (Slot 6) provides a robust example of the command system:

- `DISK_CMD_INSERT`: Payload contains a file path and write-protect status.
- `DISK_CMD_EJECT`: Payload identifies the drive (0 or 1).
- `DISK_CMD_GET_STATUS`: Synchronously returns a `DiskStatus_t` struct with LED states and errors.

---
**[Back: SimSystem //e (IIE)](Architecture-Tier-4-Disk-Format-IIE)** | **Next: [Slot 0 System Hardware](Architecture-Tier-4-Slot-0-System-Hardware)**
