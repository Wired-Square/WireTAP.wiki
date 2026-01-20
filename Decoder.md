# Decoder

The Decoder panel transforms raw CAN frames into meaningful signals using TOML-based catalog definitions.

<img width="812" height="828" alt="decoder-screenshot" src="https://github.com/user-attachments/assets/2fd89148-c4d9-444d-9325-579f792232f7" />

## Overview

The Decoder loads a signal catalog and applies it to incoming frames, extracting individual signals with their physical values, units, and descriptions. It supports both real-time decoding during live capture and offline decoding of buffered data.

## Operating Modes

### Watch Mode

Decode frames in real-time while streaming from a live source:
- Frames are decoded as they arrive
- Display updates continuously
- Data is buffered in the background for later replay

### Ingest Mode

Silent background capture without decoding overhead:
- Frames are collected without real-time decoding
- Use this for high-speed capture where decoding would cause lag
- Switch to Buffer Replay when capture completes

### Buffer Replay Mode

Decode previously captured frames:
- Scrub through the timeline
- Adjust playback speed (0.5x, 1x, 2x, 4x)
- Jump to bookmarked time ranges

## Interface Elements

### Catalog Selection

Select a catalog from the dropdown at the top. Catalogs are loaded from your configured decoder directory (set in [Settings](Settings#locations)).

### Signal List

Decoded signals appear in a table showing:

| Column | Description |
|--------|-------------|
| Signal Name | As defined in the catalog |
| Value | Decoded physical value with units |
| Raw | Raw hex value before scaling |
| Frame ID | Source frame identifier |
| Last Update | Time since last value change |

### ASCII Gutter

The gutter visualisation shows signal values as ASCII bar graphs, making it easy to spot:
- Signals at minimum or maximum
- Rapid value changes
- Stuck or unchanging signals

### Tabs

| Tab | Contents |
|-----|----------|
| **Signals** | Successfully decoded signals |
| **Unmatched** | Frames with no catalog definition |
| **Filtered** | Frames excluded by current filter |

## Time Controls

### Time Range

Limit decoding to a specific time window:
1. Set **Start Time** and **End Time** using the time inputs
2. Only frames within this range are decoded
3. Useful for focusing on specific events

### Bookmarks

Save frequently-used time ranges:
1. Set your desired time range
2. Click **Bookmark**
3. Name the bookmark
4. Access saved bookmarks from the dropdown

### Playback Controls

In Buffer Replay mode:
- **Play/Pause** - Start or stop playback
- **Speed** - 0.5x, 1x, 2x, 4x playback speed
- **Scrubber** - Drag to any point in the timeline
- **Jump** - Click bookmark to jump to saved position

## Selection Sets

Filter which frames are decoded using Selection Sets:
1. Create sets in [Discovery](Discovery#selection-sets)
2. Select a set from the dropdown
3. Only frames matching the set are decoded

This is useful for:
- Focusing on specific ECUs or message types
- Excluding noisy or irrelevant traffic
- Comparing behavior of different frame groups

## Catalog Requirements

The Decoder requires a compatible catalog file. Catalogs define:
- Frame IDs to decode
- Signal positions within each frame
- Scale, offset, and units for physical values
- Enumerated value mappings
- Multiplexing rules

See [Catalog Editor](Catalog-Editor) for creating catalogs or [Catalog Format](Catalog-Format) for the specification.

## Protocol Support

### CAN

Standard CAN decoding with:
- 11-bit and 29-bit frame IDs
- Configurable ID masking for protocol variations
- Big-endian and little-endian byte ordering
- CAN FD support (up to 64 bytes)

### Serial

Serial protocol decoding with:
- SLIP, Modbus, or delimiter framing
- Configurable frame identification
- Checksum validation

## Tips

- Use **Unmatched Frames** tab to identify messages needing catalog definitions
- The ASCII gutter helps spot signals hitting limits or changing rapidly
- Create Selection Sets in Discovery before switching to Decoder for focused analysis
- Bookmark important events during capture for quick navigation later
- Switch to Ingest Mode for high-speed capture to avoid real-time decoding overhead

## Workflow Example

1. **Capture** - Use Discovery to capture frames from your CAN network
2. **Create Catalog** - Define signals in the Catalog Editor (or use existing)
3. **Load Catalog** - Select your catalog in the Decoder dropdown
4. **Decode** - Watch signals update in real-time or replay buffered data
5. **Analyze** - Use time controls and filtering to focus on specific events

## See Also

- [Discovery](Discovery) - Capture raw frames
- [Catalog Editor](Catalog-Editor) - Create and edit signal catalogs
- [Catalog Format](Catalog-Format) - TOML specification reference
