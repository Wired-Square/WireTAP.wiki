# Calculator

The Calculator is a binary and hex analysis tool for format conversion, byte order exploration, and signal reverse-engineering.

<img width="941" height="689" alt="calculator-screenshot" src="https://github.com/user-attachments/assets/dcec27db-1907-48ab-ba5d-c84338235a99" />

## Overview

When reverse-engineering CAN data, you often need to interpret bytes in different formats and byte orders. The Calculator takes hex input and shows every possible interpretation simultaneously, making it easy to identify how values are encoded.

## Input Modes

### Hex Input

Enter raw bytes as hex values:
- Space-separated: `12 34 56 78`
- Continuous: `12345678`
- 0x-prefixed: `0x12 0x34`

### Number Input

Enter a decimal or hex number to see its byte representation:
- Decimal: `12345`
- Hex: `0x3039`

The output shows how this number would be stored in different byte orders.

### String Input

Enter ASCII text to see its hex representation:
- Input: `Hello`
- Output: `48 65 6C 6C 6F`

## Byte Order Support

The Calculator shows values in all common byte orders:

| Order | Description | Example (0x12345678) |
|-------|-------------|----------------------|
| **Big-Endian** | MSB first | `12 34 56 78` |
| **Little-Endian** | LSB first | `78 56 34 12` |
| **Mid-Little** | 16-bit LE swapped | `34 12 78 56` |
| **Mid-Big** | 16-bit BE swapped | `56 78 12 34` |

Mid-endian (mixed-endian) formats are used by some older systems and specific protocols.

## Grouping Modes

Control how bytes are grouped for interpretation:

| Mode | Groups data as |
|------|----------------|
| **1-byte** | Individual bytes |
| **2-byte** | 16-bit words |
| **4-byte** | 32-bit dwords |
| **8-byte** | 64-bit qwords |
| **Custom** | User-defined bit groupings |

## Value Representations

For each group, the Calculator displays:

| Format | Description |
|--------|-------------|
| **Hex** | Hexadecimal with optional prefix |
| **Unsigned** | Unsigned integer |
| **Signed (2's comp)** | Two's complement signed integer |
| **Signed (1's comp)** | One's complement signed integer |
| **Sign-Magnitude** | Sign bit + magnitude encoding |
| **ASCII** | Character representation |
| **Binary** | Full binary expansion |

## ByteBits Visualization

The bottom panel shows an interactive bit-level display:
- Each bit shown individually
- Click bits to toggle them
- Hover to see bit position
- Color coding for set/unset bits

## Tools

### Auto-Rotation

Automatically cycle through byte orders at a configurable interval:
1. Click **Auto-Rotate**
2. Set the interval (e.g., 2 seconds)
3. Watch the display cycle through all byte orders

Useful when you know a value but not its byte order.

### Scale Calculator

Calculate DBC-style scale and offset factors:
1. Enter two raw/physical value pairs
2. The calculator determines the scale and offset
3. Use these values in your catalog definitions

Example:
- Raw 0 = Physical 0°C
- Raw 100 = Physical 50°C
- Result: Scale = 0.5, Offset = 0

### Memory/History

Track previous inputs for comparison:
- History shows recent calculations
- Click any history item to reload it
- Compare representations side-by-side

## Common Use Cases

### Finding a Signal's Encoding

You see `B4 00` in a CAN frame and know the value should be 180:
1. Enter `B4 00` in hex input
2. Check the unsigned interpretations:
   - Big-Endian: 46080
   - Little-Endian: 180 ✓
3. The signal is little-endian, 16-bit unsigned

### Determining Scale Factor

You know raw `0x64` (100) represents 50 km/h:
1. Use the Scale Calculator
2. Enter: Raw 100 → Physical 50
3. Result: Scale = 0.5
4. Add to catalog: `scale = 0.5`

### Analyzing Unknown Bytes

Captured `FF 7F 00 00` and need to identify it:
1. Enter the bytes
2. Check all representations:
   - Little-Endian 32-bit signed: 32767 (max int16?)
   - Little-Endian 16-bit groups: 32767, 0
3. Likely a 16-bit value followed by padding

## Tips

- Use 2-byte grouping when analyzing CAN signals (most common)
- The Mid-endian formats are rare but exist in legacy systems
- Toggle bits in ByteBits to understand how values change
- History is great for comparing "before" and "after" captures
- Auto-rotate while watching live data to spot the correct byte order

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+V | Paste hex data |
| Ctrl+C | Copy current interpretation |
| Tab | Cycle through grouping modes |
| R | Toggle auto-rotation |

## See Also

- [Catalog Editor](Catalog-Editor) - Use calculated scale/offset in signal definitions
- [Discovery](Discovery) - Capture frames to analyze
- [Decoder](Decoder) - Verify your encoding assumptions
