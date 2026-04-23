# Architecture: Tier 4 - Slot 0 System Hardware

LinApple treats built-in Apple II hardware (Keyboard, Speaker, Timers) as **Slot 0 Peripherals**. This design ensures that core system components follow the same modular architecture as expansion cards.

## Virtual Slot 0

The emulator provides a "Virtual Slot 0" that acts as the backplane for built-in components. These components are initialized by the Core Bridge during `Linapple_Init` and follow the same `Peripheral_t` lifecycle.

### Components

#### System Keyboard

Translates internal key codes into Apple II keyboard strobe and latch behaviors ($C000/$C010).

#### System Speaker

Processes PCM audio and pushes it to the host via `AudioPushSamples`. It is isolated from the SDL/Qt layer entirely.

#### System Joystick

Handles PDL0-PDL3 read strobes and timing.

#### System Timers & VBlank

Manages high-frequency clock events and vertical blanking signals used by the Video core.

---
**[Back: Peripheral ABI](Architecture-Tier-4-Peripheral-ABI)** | **Next: [Integrated Debugger](Architecture-Debugger)**
