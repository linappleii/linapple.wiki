# Architecture: Tier 4 - Disk System Deep-Dive

The Disk II controller was Steve Wozniak's masterpiece: a hardware controller that did very little, pushing the complexity of sector decoding and track positioning into software. LinApple's disk system emulates this at a cycle-accurate level while providing modular support for diverse image formats.

## Concept: Virtual Media vs. Physical Hardware

At the Hardware layer, the Disk System emulates the physical mechanics of a Disk II drive: the stepper motor moves the head over the magnetic surface, and the rotational timing determines which bit is currently under that head.

The image files on the host (like `.dsk`, `.woz`, or `.nib`) are **serialized representations** of the magnetic data stored on a physical disk. The Disk System's goal is to translate these static files into a real-time bitstream that the CPU can read.

## The Emulation Pipeline

### 1. Stepper Motor Emulation

When software writes to the stepper motor soft-switches (`$C080-$C087`), **`DiskControlStepper`** tracks which of the four phase magnets are currently active.

- Moving the head is emulated as a state-machine transition.
- LinApple tracks the current head position in **half-tracks** (0 to 79), supporting the "between tracks" positions used by certain copy-protections.

### 2. Rotational Timing (`DiskUpdatePosition`)

The physical Disk II spins at 300 RPM (approx. 200ms per rotation).

- LinApple calculates how many cycles have passed since the last update and advances the disk's internal "byte pointer" (`fptr->byte`).
- This simulates the physical disk platter spinning underneath the head. When software reads from the data register (`$C08C`), it gets the byte that happens to be "under the head" at that exact microsecond.

### 3. Modular Format Drivers: The Static-to-Dynamic Translators

LinApple supports multiple disk formats via a modular driver ABI (`DiskFormatDriver_t`). These drivers act as translators:

- **`probe()`**: The driver analyzes a host-side file to determine if it can translate its data for the hardware.
- **`read_track()`**: When the head moves to a new track, the driver reads the corresponding part of the host file and "inflates" it into a 6656-byte track image.

#### Supported Formats

- [[WOZ2 (Bitstream/Flux Accurate)|Architecture-Tier-4-Disk-Format-WOZ]] - **Note: WOZ1 is not supported.**
- [[Sector-Based (DSK, DO, PO)|Architecture-Tier-4-Disk-Format-Sector-DSK-PO-DO]]
- [[Nibblized (NIB, NB2)|Architecture-Tier-4-Disk-Format-Nibblized-NIB-NB2]]
- [[SimSystem //e (IIE)|Architecture-Tier-4-Disk-Format-IIE]]

### 4. Reading & Writing

- **Read:** **`DiskReadWrite`** returns the byte from the current `trackimage` at the current `byte` offset.
- **Write:** If the controller is in "Write Mode" and the disk isn't write-protected, `DiskReadWrite` modifies the `trackimage` and marks it as **dirty**.
- When the head moves to a different track or the disk is ejected, the **Format Driver** is asked to commit the dirty track back to the host file, effectively "recording" the data onto the virtual media.

## The Disk Format ABI (`DiskFormatDriver_t`)

The interface between the Disk System and the format modules is a clean C-style ABI.

> **Note on Alpha Status**: The Disk Format ABI is currently in **Alpha (Version 0)**. It is subject to change until a future date when it will be locked down, at which point backwards compatibility will be guaranteed going forward (planned for Version 1.0 / LinApple 4.0).

| Function | Responsibility |
| :--- | :--- |
| `probe` | Inspects file header and size to claim ownership of the image. |
| `open` | Opens the file and allocates an opaque instance structure. |
| `read_track` | Populates a 6656-byte buffer with raw GCR nibbles for a specific track/phase. |
| `write_track` | Persists a 6656-byte buffer of modified nibbles back to the host file. |
| `close` | Frees resources and closes the host file. |

---
**[Back: Speaker System Deep-Dive](Architecture-Tier-4-Speaker-System-Deep-Dive)** | **Next: [WOZ Format Deep-Dive](Architecture-Tier-4-Disk-Format-WOZ)**
