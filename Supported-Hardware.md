# Supported Hardware

WireTAP supports a variety of CAN interfaces and data sources across all major platforms.

## Live CAN Hardware

### GVRET Devices (USB & TCP)

| Device | Interface | Platform | TX Support |
|--------|-----------|----------|------------|
| ESP32-RET | USB Serial | All | Yes |
| M2RET (Macchina M2) | USB Serial | All | Yes |
| CANDue | USB Serial | All | Yes |

**GVRET** (Generalized Vehicle Reverse Engineering Tool) is a protocol developed for the SavvyCAN project. These devices connect via USB serial or can be accessed remotely over TCP.

**Setup:** Create a **GVRET USB** or **GVRET TCP** profile in Settings.

**Links:**
- ESP32-RET: https://github.com/collin80/ESP32RET
- M2RET: https://github.com/collin80/M2RET

### CANable / CANable Pro

| Device | Firmware | Protocol | Platform | TX Support |
|--------|----------|----------|----------|------------|
| CANable | SLCAN | slcan | All | Yes |
| CANable | Candlelight | gs_usb | All | Yes |
| CANable Pro | SLCAN | slcan | All | Yes |
| CANable Pro | Candlelight | gs_usb | All | Yes |

Popular USB-to-CAN adapters supporting two firmware options. See [CANable Setup](CANable-Setup) for detailed flashing instructions.

**Setup:** Create an **slcan** or **gs_usb** profile depending on firmware.

**Links:**
- CANable: https://canable.io/
- Firmware: https://github.com/normaldotcom/candleLight_fw

### Other gs_usb Compatible Devices

Any device running candleLight/gs_usb firmware works with WireTAP:

| Device | Notes |
|--------|-------|
| USB2CAN | Chinese clone devices |
| CANtact | Original gs_usb device |
| candleLight | Reference implementation |
| CANable clones | Various manufacturers |

**Setup:** Create a **gs_usb** profile (Windows/macOS) or **SocketCAN** profile (Linux).

### SocketCAN (Linux Only)

| Interface Type | Examples |
|----------------|----------|
| Native CAN | Built-in CAN controllers |
| USB-CAN | gs_usb devices, PEAK-USB |
| Virtual CAN | vcan0 for testing |
| CAN-over-network | slcand, cannelloni |

Linux's native CAN subsystem supports many hardware interfaces.

**Prerequisites:**
```bash
# Load kernel modules
sudo modprobe can
sudo modprobe can_raw

# Bring up interface
sudo ip link set can0 up type can bitrate 500000
```

**Setup:** Create a **SocketCAN** profile with the interface name.

### Serial Devices

Generic serial ports for custom protocols:

| Protocol | Use Case |
|----------|----------|
| Raw | Unframed serial data |
| SLIP | RFC 1055 framing |
| Modbus RTU | Industrial devices |
| Delimiter | Custom framing |

**Setup:** Create a **Serial** profile with port, baud rate, and framing settings.

## Data Sources (Replay/Historical)

### PostgreSQL Database

Replay CAN data stored in a PostgreSQL database:
- Time-range queries
- Speed-controlled playback
- Server-side filtering

**Requirements:** PostgreSQL server with frame data in a compatible schema.

**Setup:** Create a **PostgreSQL** profile with connection details and query.

### CSV Files

Import and replay frames from CSV files:
- Standard CSV format
- Configurable column mapping
- Timestamp-based playback

**Setup:** Create a **CSV** profile with file path and column configuration.

### MQTT

Subscribe to CAN frames published via MQTT:
- Broker connection
- Topic subscriptions
- JSON or binary payloads

**Setup:** Create an **MQTT** profile with broker details and topic patterns.

### Buffer (In-Memory)

Replay frames captured during the current session:
- Automatic after streaming stops
- Speed control and scrubbing
- No configuration needed

The buffer is managed automatically by Discovery and Decoder.

## Platform Compatibility Matrix

| Device/Source | Windows | macOS | Linux |
|---------------|---------|-------|-------|
| GVRET USB | ✅ | ✅ | ✅ |
| GVRET TCP | ✅ | ✅ | ✅ |
| slcan | ✅ | ✅ | ✅ |
| gs_usb (native) | ✅ | ✅ | ❌* |
| SocketCAN | ❌ | ❌ | ✅ |
| Serial | ✅ | ✅ | ✅ |
| PostgreSQL | ✅ | ✅ | ✅ |
| CSV | ✅ | ✅ | ✅ |
| MQTT | ✅ | ✅ | ✅ |

*On Linux, gs_usb devices use SocketCAN instead.

## Bitrate Support

### Standard CAN Bitrates

| Bitrate | slcan | gs_usb | SocketCAN |
|---------|-------|--------|-----------|
| 10 Kbps | ✅ | ✅ | ✅ |
| 20 Kbps | ✅ | ✅ | ✅ |
| 50 Kbps | ✅ | ✅ | ✅ |
| 100 Kbps | ✅ | ✅ | ✅ |
| 125 Kbps | ✅ | ✅ | ✅ |
| 250 Kbps | ✅ | ✅ | ✅ |
| 500 Kbps | ✅ | ✅ | ✅ |
| 800 Kbps | ❌ | ✅ | ✅ |
| 1 Mbps | ✅ | ✅ | ✅ |

### CAN FD

CAN FD (Flexible Data-rate) is supported on:
- SocketCAN interfaces with FD-capable hardware
- GVRET devices with FD support
- gs_usb devices with FD firmware

CAN FD allows:
- Data payloads up to 64 bytes
- Higher data-phase bitrates
- Improved efficiency

## Transmission Support

Not all configurations support transmitting frames:

| Configuration | TX Support |
|---------------|------------|
| GVRET USB/TCP | ✅ |
| slcan (normal mode) | ✅ |
| slcan (silent mode) | ❌ |
| gs_usb | ✅ |
| SocketCAN | ✅ |
| PostgreSQL | ❌ |
| CSV | ❌ |
| MQTT | ❌ |

## Recommended Hardware

### For Beginners

**CANable Pro with SLCAN firmware**
- Works on all platforms out of the box
- No driver installation needed
- Affordable and widely available

### For Professional Use

**CANable Pro with Candlelight firmware**
- Higher performance
- Hardware timestamps
- Better error handling

### For Linux Users

**Any gs_usb device with SocketCAN**
- Native kernel support
- Best performance
- Full feature set

### For Remote Capture

**Raspberry Pi with WireTAP Server**
- Capture from remote locations
- Multiple CAN interfaces
- Optional PostgreSQL logging

See [WireTAP Server](WireTAP-Server) for setup instructions.

## See Also

- [CANable Setup](CANable-Setup) - Firmware flashing guide
- [Settings](Settings#io-profiles) - Creating IO profiles
- [WireTAP Server](WireTAP-Server) - Remote capture setup
