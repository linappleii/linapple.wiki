# Architecture: The Integrated Debugger

LinApple features a powerful, assembly-level integrated debugger. Unlike external debuggers, it is built directly into the emulator's execution loop, allowing for cycle-accurate inspection of the virtual hardware.

## Modal Integration

The debugger is implemented as a **State Machine** that intercepts the emulator's main loop. The application transitions between three primary execution modes:

1. **`MODE_RUNNING`:** Standard emulation. Tier 4 hardware runs at full speed.
2. **`MODE_DEBUG`:** The emulator is "paused." Tier 1 (UI) renders the debugger windows instead of the Apple II screen. The Core Bridge (Tier 3) stops hardware execution and waits for debugger commands.
3. **`MODE_STEPPING`:** A hybrid state where the CPU executes one instruction at a time, followed by a mandatory check of all breakpoints and watchpoints.

## UI Components (The Window System)

The debugger uses a custom windowing system to partition the screen into functional areas:

- **Code Window:** Displays a real-time disassembly of memory. It supports source-level debugging if symbol files are loaded.
- **Memory Window:** Provides a hex and ASCII dump of any 64KB memory bank (Main, Aux, or Slot ROMs).
- **Console Window:** A command-line interface for entering debugger commands (e.g., `G`, `S`, `BP`, `DUM`).
- **Status Window:** Displays the current state of the 6502 registers (`A`, `X`, `Y`, `PC`, `SP`) and processor flags.

## The Debugging Pipeline

### 1. Breaking into the Debugger

The transition from `MODE_RUNNING` to `MODE_DEBUG` occurs when:

- The user presses the **Toggle Key** (`F7`).
- The CPU encounters a `BRK` instruction (optional).
- A **Breakpoint** condition is met (PC match, Memory Read/Write, or Register comparison).

### 2. Breakpoint Logic (`src/Debugger/Debugger_Breakpoints.cpp`)

Breakpoints in LinApple are highly granular. They are checked in the `DebugContinueStepping` loop *before* an instruction is executed.

- **Address Breakpoints:** Trigger when `regs.pc` matches a specific address.
- **Memory Watches:** Trigger when a specific memory location is read from or written to.
- **Register Watches:** Trigger when a register (e.g., `A`) meets a condition (e.g., `A > $80`).

### 3. Disassembly & Assembly

The debugger includes a two-way translator:

- **Disassembler:** Translates raw bytes from `mem[]` into 6502/65C02 mnemonics for the Code Window.
- **Mini-Assembler:** Allows the user to type mnemonics directly into the console to patch memory (e.g., `ASM 300:LDA #$00`).

### 4. Profiling & Benchmarking

The debugger tracks execution statistics with cycle precision:

- **Opcode Profiling:** Tracks how many cycles each instruction consumes, helping developers identify bottlenecks in Apple II software.
- **Trace Logging:** Can output every executed instruction to a file (`linapple.trace`) for post-mortem analysis of complex logic.

## Summary of Tier Interaction

- **Tier 1 (UI):** Captures debugger-specific keys and renders the windowed text interface.
- **Tier 2 (Frontend):** Manages the modal switch between the "Apple Screen" and the "Debugger Screen."
- **Tier 3 (Logic):** Orchestrates the stepping logic and command parsing.
- **Tier 4 (Hardware):** Provides the raw data (Memory, Registers) for the debugger to inspect and modify.

---
**[Back: Slot 0 System Hardware](Architecture-Tier-4-Slot-0-System-Hardware)** | **Next: [Font & Character Set System](Architecture-Fonts)**
