# Transmit

The Transmit panel allows you to send CAN frames to your network, either as single transmissions or scheduled repeating messages.

<img width="941" height="689" alt="transmit-screenshot" src="https://github.com/user-attachments/assets/365b308c-62eb-43fe-ab56-4d49962a01e0" />

## Overview

Use Transmit to:
- Send test frames during development
- Simulate ECU behaviour
- Trigger specific vehicle functions
- Test your decoding setup with known data

## Interface Tabs

### CAN Tab

Build and send standard CAN frames:

| Field | Description |
|-------|-------------|
| **Frame ID** | 11-bit (standard) or 29-bit (extended) identifier |
| **Extended** | Toggle for 29-bit extended IDs |
| **DLC** | Data Length Code (0-8, or up to 64 for CAN FD) |
| **Data** | Payload bytes in hex (space-separated) |

Click **Send** to transmit the frame once.

### Serial Tab

Send serial data with configurable encoding:

| Field | Description |
|-------|-------------|
| **Data** | Payload to send |
| **Encoding** | Raw hex, ASCII text, or SLIP-encoded |
| **Framing** | Optional framing/delimiter options |

### Queue Tab

Manage scheduled transmissions:

| Column | Description |
|--------|-------------|
| **Frame** | Frame ID and data preview |
| **Interval** | Repeat interval in milliseconds |
| **Count** | Sent count / total (or ∞ for continuous) |
| **Status** | Running, Paused, or Stopped |
| **Actions** | Pause, Resume, Stop, Delete |

### History Tab

View previously sent frames:
- Timestamp of transmission
- Frame ID and data
- Success/failure status
- Click to reload into the editor

## Sending Frames

### Single Transmission

1. Enter the frame ID and data in the CAN tab
2. Click **Send**
3. The frame is transmitted immediately
4. Check History tab to confirm

### Repeated Transmission

1. Build your frame in the CAN tab
2. Set the **Interval** (in milliseconds)
3. Set the **Count** (number of times, or leave blank for infinite)
4. Click **Add to Queue**
5. The frame appears in the Queue tab and starts transmitting

## Session Selection

Choose which IO session to use for transmission:
- Dropdown shows all active sessions
- Sessions are created when you connect to a device
- Multiple sessions allow transmitting to different buses simultaneously

The session indicator shows connection status:
- 🟢 Connected - Ready to transmit
- 🔴 Disconnected - Cannot transmit

## Signal Picker

If you have a catalog loaded, use the Signal Picker to build frames:
1. Click **Pick Signal** in the frame editor
2. Select a frame from your catalog
3. Adjust signal values using sliders or inputs
4. The data bytes update automatically
5. Send the constructed frame

This is useful for:
- Sending frames with correct signal encoding
- Testing decoder setups with known values
- Simulating specific vehicle states

## Queue Management

### Pause/Resume

Click the pause button to temporarily stop a queued transmission. Click again to resume from where it left off.

### Stop

Permanently stop a transmission. The queue entry remains for reference but won't continue.

### Delete

Remove a transmission from the queue entirely.

### Bulk Actions

- **Pause All** - Pause all running transmissions
- **Stop All** - Stop all transmissions
- **Clear** - Remove all queue entries

## Safety Considerations

**Warning:** Transmitting frames to a live CAN network can affect vehicle or equipment operation. Always:

- Test on isolated networks first
- Know what frames you're sending and their effects
- Have a way to disconnect quickly if needed
- Never transmit to safety-critical systems without proper precautions

## Tips

- Use the History tab to quickly resend previous frames
- Set up common test frames in the Queue for repeated use during development
- The Signal Picker ensures correct bit packing when using catalog definitions
- Test your decoder by transmitting known values and verifying the decode

## Example: Testing a Decoder

1. Create a signal catalog with a frame definition
2. Load the catalog in the Decoder
3. In Transmit, use Signal Picker to select the frame
4. Set signal values to known test values
5. Send the frame
6. Verify the Decoder shows the expected values

## See Also

- [Discovery](Discovery) - Capture frames from your network
- [Decoder](Decoder) - Verify transmitted frames are decoded correctly
- [Supported Hardware](Supported-Hardware) - Hardware that supports transmission
