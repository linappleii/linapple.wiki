# Architecture: Tier 2 - Event Handling Deep-Dive

Every modern Operating System (Linux, Windows, macOS) communicates with programs by sending a continuous stream of **Signals** (or "Events") to a queue. These signals tell the program things like "The user just pressed the 'A' key," "The mouse moved two pixels to the right," or "The user clicked the 'X' button to close the window."

In LinApple, the Frontend (Tier 2) is the only part of the system that "listens" to these signals. Its job is to capture these host-specific signals and translate them into a form the Apple II emulator can understand.

## The Event Pipeline: From OS to Emulator

The following process occurs every time you interact with the host machine while LinApple is running.

### 1. Capturing the Signal (The Listener)

The Frontend (e.g., SDL3 or Qt) implements an **Event Loop**. This loop constantly asks the Operating System: *"Has anything happened since the last time I checked?"*

- **Example**: If you press the 'Shift' key, the OS sends a "Key Down" signal to the Frontend's queue.
- **The Signal**: At this stage, the signal is a raw, host-specific data structure (like an `SDL_Event`). It contains technical details like "Scancode 225" and "Modifier 0x0001."

### 2. Translating the Signal (The Adapter)

The Frontend passes this raw signal to **Tier 1 (User I/O)** logic. Tier 1 acts as a "Translator." It looks at the host-specific signal and decides what it means for the Apple II.

- **Example**: Tier 1 sees "Scancode 225" and knows that on this host, it represents the **Left Shift** key.
- **The Intent**: Tier 1 translates this into a **`LinAppleKey`**—an abstract, platform-agnostic identifier (like `LINAPPLE_KEY_LSHIFT`).

### 3. Executing the Intent (The Core API)

Once the intent is known, the Frontend makes a call to the **Core Bridge (Tier 3)** via the `LinAppleCore.h` API.

- **Example**: It calls **`Linapple_SetKeyState(APPLE_SHIFT_CODE, true)`**.
- **The Result**: The Core Bridge now knows that the "Shift" signal should be sent to the virtual hardware. It doesn't know (and doesn't care) whether the original signal came from an SDL3 window, a Qt dialog, or a headless network command.

## Why This Decoupling Matters

This "Event Handling" architecture ensures that LinApple is truly portable:

- **Adding a new Frontend (e.g., Qt)**: You only need to write a new "Listener" that captures Qt's specific signals. You then use the existing Tier 1 "Translator" to turn them into LinApple intents.
- **Running Headless**: In a headless environment (like a server or a CPU test), there is no OS event queue. Instead, a script can call the `Linapple_SetKeyState` API directly, and the emulator will behave exactly as if a human had pressed a physical key.

## Key Types of Handled Signals

- **Input Signals**: Keyboard presses, mouse clicks, and joystick movements.
- **Window Signals**: Resizing the window, minimizing the application, or losing/gaining "focus" (when the user clicks into or out of the emulator window).
- **System Signals**: Requesting a "Reset" or "Power Off" (typically triggered by host-specific shortcuts like `Ctrl+F2`).

---
**[Back: Common Infrastructure](Architecture-Tier-2-Common-Infrastructure)** | **Next: [Tier 3 - Logic](Architecture-Tier-3-Logic)**
