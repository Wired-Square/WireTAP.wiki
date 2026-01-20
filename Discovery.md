# Discovery

The Discovery panel is your primary tool for capturing and exploring raw CAN or serial data from any connected source.

<img width="812" height="828" alt="discovery-screenshot" src="https://github.com/user-attachments/assets/a6c31d57-a4d7-4509-8f4f-72196cd42603" />

## Overview

Discovery captures frames in real-time from your configured IO source and displays them in a scrolling list. Each unique frame ID is tracked, making it easy to identify all message types present on your network.

## Data Modes

### CAN Mode

Captures standard CAN frames with:
- **Frame ID** - Standard (11-bit) or Extended (29-bit) identifiers
- **Data Length** - 0-8 bytes (or up to 64 bytes for CAN FD)
- **Payload** - Raw data bytes displayed in hex
- **Timestamp** - Capture time with microsecond precision

### Serial Mode

Captures raw bytes from serial devices with configurable framing:
- **SLIP encoding** - RFC 1055 Serial Line IP framing
- **Modbus RTU** - Standard Modbus framing with CRC
- **Delimiter-based** - Custom byte delimiters
- **Raw bytes** - No framing, capture everything

## Capture Workflow

### 1. Select a Profile

Choose an IO profile from the dropdown at the top of the panel. Profiles are configured in [Settings](Settings#io-profiles).

### 2. Start Streaming

Click **Start** to begin capturing frames. The status indicator shows connection state:
- Green: Connected and receiving data
- Yellow: Connected, no data
- Red: Disconnected or error

### 3. Explore Frames

As frames arrive, they appear in the main list. The **Unique Frames** counter shows how many distinct frame IDs have been seen.

### 4. Stop and Analyze

Click **Stop** to end streaming. The captured data remains in the buffer for analysis, export, or playback in the [Decoder](Decoder).

## Interface Elements

### Toolbar

| Button | Function |
|--------|----------|
| **Start/Stop** | Begin or end frame capture |
| **Clear** | Remove all captured frames from the buffer |
| **Export** | Save frames to file (CSV, JSON, DBC, LOG, HEX, BIN) |
| **Toolbox** | Open analysis tools |

### Frame List

Each row displays:
- Frame ID (hex)
- Data bytes (hex, space-separated)
- Timestamp
- Selection checkbox (for filtering)

Click a frame to select it. Use Shift+Click for range selection or Ctrl+Click for multi-select.

### Selection Sets

Group frames into named sets for filtering:
1. Select frames in the list
2. Click **Create Set** in the toolbar
3. Name your selection set
4. Use the set dropdown to filter the display

Selection sets carry over to the Decoder for focused signal analysis.

## Analysis Tools (Toolbox)

Access these tools via the **Toolbox** button:

### Payload Change Analysis

Identifies which bits change between consecutive frames with the same ID. Useful for:
- Finding signal boundaries
- Identifying counters and checksums
- Detecting unused payload regions

Results show a bit-level heatmap of changes.

### Frame Order Analysis

Analyzes the temporal ordering of frames to identify:
- Message sequences and patterns
- Request-response pairs
- Periodic vs. event-driven messages

## Buffer Management

### No-Limit Mode

By default, Discovery limits the buffer to prevent memory issues. Enable **No-Limit Mode** to capture high-speed streams without dropping frames.

### Buffer Transition

When streaming stops, Discovery automatically transitions to buffer replay mode. The captured frames remain available for:
- Scrolling through history
- Exporting to file
- Sending to the Decoder

## Export Formats

| Format | Extension | Use Case |
|--------|-----------|----------|
| CSV | `.csv` | Spreadsheet analysis, database import |
| JSON | `.json` | Programmatic processing |
| DBC | `.dbc` | Import to other CAN tools |
| LOG | `.log` | Text-based review |
| HEX | `.hex` | Raw hex dump |
| BIN | `.bin` | Binary data |

## Tips

- Use Selection Sets to focus on specific message types before sending to the Decoder
- Enable timestamps in Settings for precise timing analysis
- The Payload Change Analysis is excellent for reverse-engineering unknown protocols
- Export to CSV for detailed analysis in spreadsheet software

## See Also

- [Decoder](Decoder) - Decode captured frames using signal catalogs
- [Settings](Settings) - Configure IO profiles and display options
- [Supported Hardware](Supported-Hardware) - Compatible CAN interfaces
