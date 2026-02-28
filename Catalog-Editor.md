# Catalog Editor

The Catalog Editor provides a visual interface for creating and editing signal catalogs used by the Decoder.

<img width="943" height="755" alt="Screenshot 2026-02-28 at 5 16 55 pm" src="https://github.com/user-attachments/assets/45c317d7-e731-40e3-8ded-7209519d5983" />

## Overview

Signal catalogs are TOML files that define how raw CAN frames are decoded into meaningful signals. The Catalog Editor lets you build these definitions visually or edit the raw TOML directly.

## Editing Modes

### UI Mode

A tree-based visual editor with:
- Hierarchical navigation (Catalog → Frames → Signals → Mux Cases)
- Form-based editing for each element
- Drag-and-drop reordering
- Real-time validation

### Text Mode

Raw TOML editing with:
- Syntax highlighting
- Error indicators
- Full control over the file format
- Find and replace functionality

Toggle between modes using the **UI/Text** switch in the toolbar.

## Catalog Structure

### Metadata

Top-level catalog information:
- **Name** - Display name for the catalog
- **Version** - Semantic version (e.g., 1.0.0)
- **Author** - Creator name
- **Organisation** - Company or project name
- **Description** - Purpose and scope of the catalog

### Protocols

Each catalog can define frames for multiple protocols:

| Protocol | Use Case |
|----------|----------|
| **CAN** | Standard CAN bus communication |
| **Serial** | Serial protocols with custom framing |
| **Modbus** | Modbus RTU devices |

### Frames

Frame definitions include:
- **ID** - Frame identifier (hex for CAN)
- **Name** - Human-readable name
- **Description** - Purpose of this message
- **Length** - Data length in bytes
- **Interval** - Expected transmission interval (ms)
- **Signals** - List of signals within the frame

### Signals

Signal definitions include:

| Property | Description |
|----------|-------------|
| **Name** | Signal identifier |
| **Start Bit** | Position in the frame (0-indexed) |
| **Length** | Size in bits |
| **Byte Order** | Big-endian or Little-endian |
| **Scale** | Multiplier for raw value |
| **Offset** | Added after scaling |
| **Min/Max** | Valid range for the physical value |
| **Unit** | Physical unit (e.g., "km/h", "°C") |
| **Values** | Enumerated value mappings |

### Multiplexing

For frames with multiplexed content:
- **Multiplexor Signal** - The signal that determines the mux case
- **Mux Cases** - Different signal layouts based on multiplexor value
- **Static Signals** - Signals present regardless of mux value

WireTAP supports both standard 8-bit multiplexing and 16-bit dynamic multiplexing.

## Creating a Catalog

### From Scratch

1. Click **New Catalog** in the toolbar
2. Enter metadata (name, version, etc.)
3. Add a protocol section (CAN, Serial, or Modbus)
4. Add frames under the protocol
5. Add signals to each frame
6. Save the catalog

### From Existing Data

1. Capture frames in [Discovery](Discovery)
2. Export frame IDs to create a template
3. Open in Catalog Editor
4. Add signal definitions based on analysis

### From DBC File

1. Import an existing DBC file
2. WireTAP converts it to TOML format
3. Edit as needed in the Catalog Editor

## Tree Navigation

The left panel shows a hierarchical tree:

```
📄 My Catalog
├── 📋 Metadata
├── 🚗 CAN
│   ├── 📨 Engine (0x100)
│   │   ├── 📊 RPM
│   │   ├── 📊 Coolant_Temp
│   │   └── 📊 Throttle_Position
│   └── 📨 Transmission (0x200)
│       └── 📊 Gear
└── 📟 Serial
    └── 📨 Sensor_Data
```

Click any node to edit it in the right panel.

## Frame Editor

When a frame is selected:

### Basic Properties
- ID, Name, Description
- Data length
- Expected interval

### Default Settings
- Default byte order for signals
- Default endianness

### Header Fields (Serial/Modbus)
- Protocol-specific header definitions
- Checksum configuration

## Signal Editor

When a signal is selected:

### Position
- Start bit and length
- Byte order visualization

### Scaling
- Scale factor and offset
- Formula: `physical = (raw × scale) + offset`

### Range
- Minimum and maximum values
- Unit string

### Enumerated Values
For signals with discrete states:
```toml
[values]
0 = "Off"
1 = "On"
2 = "Error"
```

## Validation

The editor validates catalogs in real-time:
- Signal positions don't overlap
- Start bit + length fits within frame
- Required fields are present
- TOML syntax is correct

Errors appear as red indicators in the tree and error messages in the status bar.

## Export Options

### DBC Export

Export to Vector DBC format for use in other tools:
1. Click **Export** in the toolbar
2. Select **DBC Format**
3. Choose output location

Note: Some WireTAP-specific features may not export to DBC.

## Tips

- Use the **Duplicate** function to create similar frames quickly
- The Preview pane shows how a frame will decode with sample data
- Toggle to Text Mode to copy/paste sections between catalogs
- Use consistent naming conventions for signals (e.g., `ECU_SignalName`)
- Add descriptions to help future users understand each signal

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+S | Save catalog |
| Ctrl+F | Find in text mode |
| Ctrl+D | Duplicate selected item |
| Delete | Remove selected item |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |

## See Also

- [Decoder](Decoder) - Use catalogs to decode frames
- [Catalog Format](Catalog-Format) - TOML specification reference
- [Discovery](Discovery) - Capture frames to analyze
