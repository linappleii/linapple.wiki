# Architecture: Tier 4 - Sector-Based Disk Formats (DSK, DO, PO)

Sector-based formats are the most common legacy disk images. They store the logical data of the disk (16 sectors per track, 256 bytes per sector) rather than the raw magnetic bitstream.

## DOS Order (DO/DSK) vs. ProDOS Order (PO)

Physical sectors on an Apple II disk are not arranged linearly (0, 1, 2...). To improve performance, they are "interleaved."

- **DO (DOS Order)**: Physical sectors are mapped according to the DOS 3.3 filesystem's expectations.
- **PO (ProDOS Order)**: Physical sectors are mapped according to the ProDOS filesystem's expectations.
- **Heuristic Probing**: LinApple's drivers (`DoDriver` and `PoDriver`) distinguish between these by inspecting the **VTOC** (Volume Table of Contents) or the **ProDOS Bitmap** in the file's header to determine the correct mapping.

## The GCR Translation Bridge

Since the virtual Disk II hardware only knows how to read "nibbles" (GCR encoded data), sector-based drivers must perform a conversion:

1. **Read Track**: When the hardware requests a track, the driver reads the 16 sectors (4096 bytes) from the host file.
2. **GCR Encoding**: The driver uses **`DiskGCR.cpp`** to wrap each sector in hardware headers (D5 AA 96), perform 6-and-2 encoding, and calculate checksums.
3. **Result**: A 6656-byte "Nibblized" track image is created in memory, which the hardware then "spins" under its virtual read-head.

## Writing Data

When the CPU writes to a sector-based disk:

1. The hardware modifies the 6656-byte nibble buffer in memory.
2. The driver performs **GCR Decoding** to extract the original 256 bytes of data.
3. The driver writes those 256 bytes back to the specific offset in the host file.

---
**[Back: WOZ Format Deep-Dive](Architecture-Tier-4-Disk-Format-WOZ)** | **Next: [Nibblized Formats (NIB, NB2)](Architecture-Tier-4-Disk-Format-Nibblized-NIB-NB2)**
