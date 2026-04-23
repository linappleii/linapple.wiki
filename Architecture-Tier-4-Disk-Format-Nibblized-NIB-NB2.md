# Architecture: Tier 4 - Nibblized Disk Formats (NIB, NB2)

Nibblized formats are "halfway" between sector images and flux-accurate bitstreams. They store raw GCR nibbles exactly as they appear on the disk, but without the precision timing of WOZ.

## NIB (Standard Nibble Image)

A standard NIB file is exactly 232,960 bytes. It consists of 35 tracks, with each track consuming exactly **6656 bytes**.

- **Mapping**: The driver performs a simple linear mapping: `file_offset = track * 6656`.
- **Hardware Integration**: Because NIB data is already GCR-encoded, the `NibDriver` can copy data directly from the host file into the hardware's track buffer without any translation.

## NB2 (6384-byte Nibble Image)

NB2 is an alternative nibblized format used by some older emulators. It stores only **6384 bytes** per track.

- **LinApple Handling**: The `Nb2Driver` reads the 6384 bytes from the host file and "pads" or "wraps" them to fit the standard 6656-byte buffer used by the virtual Disk II controller. This ensures compatibility with images created by other tools.

## Advantages and Limitations

- **Advantage**: NIB images can store many copy-protected disks that rely on non-standard sector headers or altered interleaving that would break a standard DSK image.
- **Limitation**: Unlike WOZ, NIB cannot represent "weak bits" or variable track lengths, meaning it still fails on the most advanced copy-protection schemes.

---
**[Back: Sector-Based Formats](Architecture-Tier-4-Disk-Format-Sector-DSK-PO-DO)** | **Next: [SimSystem //e (IIE)](Architecture-Tier-4-Disk-Format-IIE)**
