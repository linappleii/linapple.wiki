# Architecture: Tier 4 - Speaker System Deep-Dive

The Apple II speaker is a remarkably simple piece of hardware: it is a one-bit transducer (a "clicker") controlled by a single memory-mapped I/O address. In LinApple, this simplicity is emulated with high precision using the Peripheral ABI.

## The Hardware Perspective: Toggling `$C030`

On a physical Apple II, accessing the memory address `$C030` (whether reading or writing) toggles the voltage level to the speaker cone. Each access moves the cone from "out" to "in" or vice versa. By toggling this address at specific frequencies, software produces sound.

## The LinApple Pipeline: From `STA $C030` to PCM

### 1. Memory Access Capture

When the 6502 CPU core executes an instruction like `STA $C030`, it triggers a memory write. The memory core looks up the handler for the `$C0xx` range in its `IOWrite` table.

Because the Speaker peripheral registers itself using `RegisterDirectIO` during initialization, the memory core dispatches the call directly to **`Speaker_Toggle`**.

### 2. Cycle-Exact Event Recording

`Speaker_Toggle` does not produce sound immediately. Instead, it records a **toggle event**:

- It captures the exact system cycle (`g_nCumulativeCycles`) when the toggle occurred.
- It flips its internal `state` (true/false).
- It adds this event to a fixed-size buffer.

### 3. Waveform Synthesis (The "Think" Phase)

The Core Bridge calls the speaker's `think()` function once per frame (approx. every 17,030 cycles). This triggers **`Speaker_GenerateSamples`**, which performs the heavy lifting:

- It looks at the current clock speed (approx. 1.023 MHz) and the target sample rate (e.g., 44,100 Hz).
- For each output sample (a 22.6-microsecond window), it calculates the average speaker state.
- **Why averaging?** If the CPU toggled the speaker 5 times during a single 1/44100th of a second window, the speaker wasn't purely "on" or "off." It was "on" for a percentage of that window. This averaging produces the correct high-frequency "clicks" and "buzzes" that Apple II users expect.
- The result is a stream of 16-bit signed PCM samples.

### 4. Audio Routing (The "Push" Phase)

The Speaker peripheral then uses the `HostInterface_t->AudioPushSamples` service.

- In the Core Bridge, this is mapped to a callback that was registered by the Frontend.
- The samples are then handed off to **Tier 1** for physical playback.

## Summary of Decoupling

The Speaker peripheral knows **nothing** about the host OS or the 6502's `STA` instruction. It only knows that "someone" triggered an I/O event at a specific cycle count, and it provides a stream of samples to a "host" that knows how to play them. For details on how these samples reach your actual speakers, see the **[[Audio Presentation|Architecture-Tier-1-User-IO]]** section of Tier 1.

---
**[Back: 6502 CPU Deep-Dive](Architecture-Tier-4-CPU-Deep-Dive)** | **Next: [Disk System Deep-Dive](Architecture-Tier-4-Disk-System-Deep-Dive)**
