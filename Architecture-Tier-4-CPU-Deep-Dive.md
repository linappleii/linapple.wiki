# Architecture: Tier 4 - 6502 CPU Deep-Dive

LinApple features a high-performance, cycle-accurate emulation of the MOS 6502 and WDC 65C02 processors. The implementation is optimized for speed using a macro-heavy approach while maintaining strict behavioral accuracy.

## Execution Core: The Fetch-Decode-Execute Loop

The primary entry point for CPU execution is `CpuExecute(uint32_t cycles)` in `src/apple2/CPU.cpp`.

### 1. The Main Loop

The core loop fetches the opcode at `regs.pc`, increments the program counter, and dispatches the instruction via a massive `switch` statement.

- **Wait States:** The CPU doesn't just run instructions; it tracks time. The `CYC(n)` macro adds base cycles and `uExtraCycles` (from page boundary crosses or branch targets) to the frame's total.
- **Register State:** Registers (`a`, `x`, `y`, `ps`, `sp`, `pc`) are maintained in a global `regs` structure. For performance, internal flags (`flagc`, `flagn`, `flagz`, `flagv`) are often unrolled from the Processor Status register during execution and packed back only when needed (e.g., for `PHP` or interrupts).

### 2. Addressing Mode Macros

LinApple uses C macros to implement 6502 addressing modes efficiently:

- **`ABS` (Absolute):** Fetches a 16-bit address.
- **`INDY` (Indirect Indexed):** The most complex mode. It fetches a zero-page pointer, adds Y, and checks for **Page Boundary Crossing**.
- **Page Boundary Logic:** If an indexed access (like `LDA $20F0,X`) crosses a 256-byte page boundary, the `CHECK_PAGE_CHANGE` macro adds an extra clock cycle, matching the real hardware's behavior.

## NMOS vs. CMOS (6502 vs. 65C02)

The Apple IIe Enhanced uses the 65C02, which fixed several bugs and added new instructions (`BRA`, `PHX`, `PHY`, etc.). LinApple emulates these differences faithfully:

### The `JMP ($XXFF)` Bug

In the original **NMOS 6502**, a `JMP ($xxFF)` failed to wrap around correctly, fetching the high byte from `$xx00` instead of `$(xx+1)00`.

- **LinApple's Solution:** Separate `IABSNMOS` and `IABSCMOS` macros. The NMOS version explicitly emulates this hardware bug, which some early Apple II copy-protection schemes relied upon.

### Illegal Opcodes

The NMOS 6502 has several "illegal" or "undocumented" opcodes (e.g., `ALR`, `ANC`, `LAS`).

- LinApple supports the full **Adam Vardy** list of undocumented instructions.
- These are **disabled** when in Enhanced //e mode (65C02), as the 65C02 redefined those opcode slots for new instructions or NOPs.

## Interrupt Handling

LinApple manages interrupts using a bitmask approach (`g_bmIRQ` and `g_bmNMI`).

### IRQ (Interrupt Request)

Devices like the Mockingboard or Mouse Card call `CpuIrqAssert(IRQ_SOURCE)`. This sets a bit in `g_bmIRQ`.

- The CPU checks `g_bmIRQ` only when the `I` (Interrupt Disable) flag in `regs.ps` is clear.
- To balance performance and latency, IRQs are checked every `IRQ_CHECK_TIMEOUT` cycles (defaulting to 16).

### NMI (Non-Maskable Interrupt)

Triggered by `CpuNmiAssert`. Unlike IRQs, NMIs cannot be disabled by the CPU.

- LinApple emulates the **Edge-Triggered** nature of the NMI line. An NMI only fires on a "flank" (transition from low to high), preventing a held NMI line from repeatedly interrupting the CPU.

## Memory Integration: `READ` and `WRITE`

The CPU interacts with the rest of the system via the `READ` and `WRITE` macros.

- **Memory Map Dispatch:** If an address is in the `$C000-$C0FF` range, the macros dispatch to `IOMap_Dispatch` in `src/apple2/Memory.cpp`.
- **Soft-Switches:** Writing to a soft-switch (like `$C001`) might change the entire memory map for the next `READ` operation, necessitating the complex page-table logic described in the Tier 4 overview.

---
**[Back: Tier 4 Overview](Architecture-Tier-4-Hardware)** | **Next: [Speaker System Deep-Dive](Architecture-Tier-4-Speaker-System-Deep-Dive)**
