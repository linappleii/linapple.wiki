# Architecture: Tier 2 - Frontend

The Frontend layer acts as the **Host-to-Core Adapter**. Its primary mission is to translate host-specific resources (OS windowing, signals/events, audio drivers) into the abstract representations used by the LinApple Core.

## Section Overview

Any frontend implementation (SDL3, Qt, Headless, Emscripten) is responsible for the following four pillars:

1. **Host Initialization:** Initializing its own OS-specific subsystems (e.g., SDL3, Qt, or a Wayland compositor).
2. **The Event Listener:** Listening for host-specific signals from the Operating System.
3. **The Drive Loop:** Driving the emulation "heartbeat" at a consistent 60Hz.
4. **The Output Sink:** Consuming the final data provided by the Core for Video and Audio.

## Detailed Documents

- [[Architecture: Tier 2 - Common Infrastructure|Architecture-Tier-2-Common-Infrastructure]]: Shared application logic like `AppController` and `AppConfig` that stays the same regardless of the host library.
- [[Architecture: Tier 2 - Event Handling Deep-Dive|Architecture-Tier-2-Event-Handling-Deep-Dive]]: How host signals (from SDL3, Qt, etc.) are captured and translated into emulator intent.
- [[Architecture: Tier 2 - Frontend Implementations|Architecture-Tier-2-Implementations]]: Comparisons between current and future frontend implementations (SDL3, Qt, Headless).

---
**[Back: Tier 1 - User (I/O)](Architecture-Tier-1-User-IO)** | **Next: [Tier 2 - Common Infrastructure](Architecture-Tier-2-Common-Infrastructure)**
