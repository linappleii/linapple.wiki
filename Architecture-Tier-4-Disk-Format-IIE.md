# Architecture: Tier 4 - SimSystem //e Disk Format (IIE)

The **IIE** format is a specialized image type used by the SimSystem //e emulator. It is essentially a wrapper around standard disk data that includes additional metadata.

## Format Structure

An IIE file contains a header that identifies the machine configuration and disk type.

- **Metadata**: The header can specify whether the disk should be treated as a 140KB floppy or a different machine-specific medium.
- **Data Payload**: Following the metadata, the file contains the standard sector data (similar to a DSK or PO image).

## LinApple Implementation

The `IieDriver` parses the SimSystem-specific header and extracts the raw disk data. It then treats the payload exactly like a standard sector-based image, using the same **GCR Translation Bridge** and `DiskGCR.cpp` encoding logic to present the data to the virtual Disk II hardware.

---
**[Back: Nibblized Formats](Architecture-Tier-4-Disk-Format-Nibblized-NIB-NB2)** | **Next: [Peripheral ABI](Architecture-Tier-4-Peripheral-ABI)**
