# Architecture: Tier 4 - Hardware

Tier 4 contains the **Virtual Hardware** of the Apple II. It is strictly limited to instruction emulation and peripheral hardware logic.

## Section Overview

The hardware layer implements the virtual circuitry. Its primary goals are precision and modularity.

1. **CPU Execution Core:** Emulating the 6502 (NMOS or CMOS) instructions, cycle-by-cycle.
2. **Memory Architecture:** Managing the complex bank-switching and soft-switch logic ($C000-$C07F).
3. **Video Synthesis:** Translating Apple II memory bytes into RGBA pixels in real-time.
4. **Peripheral ABI:** A standardized interface (`Peripheral_t`) that all hardware components—including built-in motherboard components—must implement.

## Detailed Information

### Core Components

- [[Architecture: Tier 4 - 6502 CPU Deep-Dive|Architecture-Tier-4-CPU-Deep-Dive]] (How instructions, interrupts, and cycles are emulated).
- [[Architecture: Tier 4 - Speaker System Deep-Dive|Architecture-Tier-4-Speaker-System-Deep-Dive]] (How memory pokes become sound).
- [[Architecture: Tier 4 - Disk System Deep-Dive|Architecture-Tier-4-Disk-System-Deep-Dive]] (How the stepper motor and bit-stream timing are emulated).

### Slot-Based Modular Hardware (The Peripheral ABI)

LinApple treats everything as a peripheral. Each peripheral implements the `Peripheral_t` interface and interacts with the system **only** through a provided `HostInterface_t`.

- **Slot 0 (The Motherboard):** Peripherals for built-in hardware like the **Keyboard**, **Speaker**, and **Joystick**. These are registered in Slot 0 and behave exactly like external cards.
- **Slots 1-7 (Expansion):** Modular cards like the **Disk II**, **Mockingboard**, or **Super Serial Card**.
- **The ABI Deep Dives:**
  - [[Architecture: Tier 4 - Peripheral ABI|Architecture-Tier-4-Peripheral-ABI]]
  - [[Architecture: Tier 4 - Slot 0 System Hardware|Architecture-Tier-4-Slot-0-System-Hardware]]

---
**[Back: Core API](Architecture-Tier-3-Core-API)** | **Next: [6502 CPU Deep-Dive](Architecture-Tier-4-CPU-Deep-Dive)**
