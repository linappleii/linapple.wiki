# Architecture: Tier 4 - WOZ Disk Format Deep-Dive

The **WOZ** format (specifically Version 2.0) is the modern standard for flux-accurate Apple II disk imaging. Unlike simpler formats, WOZ captures the exact bitstream timing and copy-protection tricks used by original software.

## Supported Versions: WOZ2 Only

LinApple currently **only supports the WOZ Version 2.0 specification**.

- **WOZ1 Support**: There is currently no support for the older WOZ1 format. Images in WOZ1 format must be converted to WOZ2 for use with LinApple.
- **WOZ2 Identification**: A valid WOZ2 file starts with the 8-byte signature: `WOZ2\xFF\n\r\n`.

## Structure and Header

A WOZ2 file is structured into "Chunks" (similar to RIFF or PNG):

- **`INFO`**: Metadata about the disk (machine type, write protection, side count).
- **`TMAP`**: The **Track Map**. Maps each of the 160 possible quarter-tracks to a data block in the `TRKS` chunk.
- **`TRKS`**: The **Track Data**. Contains the raw bitstream data and timing information for each recorded track.

## The Emulation Challenge: Variable Bitstreams

On a physical disk, the number of bits per track can vary. WOZ handles this by storing the raw bitstream as it was sampled by hardware.

- **LinApple Implementation**: The `Woz2Driver` reads the `TRKS` chunk and uses a specialized bit-streaming engine.
- **Bit Recovery**: Since the Apple II Disk II controller is an asynchronous state machine, `Woz2Driver` must scan for **Sync Bytes** (sequences of $FF with specific timing) to correctly align the virtual head with the bitstream stored in the file.

## Reading a Track

When the hardware layer requests a track via `read_track`:

1. The driver consults the **TMAP** to find the correct data index for the current half-track phase.
2. It reads the raw bitstream from the host file.
3. It populates the 6656-byte `trackimage` with normalized GCR nibbles, ensuring that timing-sensitive protections (like "half-tracking" or "long tracks") are preserved for the CPU.

---
**[Back: Disk System Deep-Dive](Architecture-Tier-4-Disk-System-Deep-Dive)** | **Next: [Sector-Based Formats (DSK, DO, PO)](Architecture-Tier-4-Disk-Format-Sector-DSK-PO-DO)**
