# CANable Setup

This guide covers setting up CANable and CANable Pro devices with both SLCAN and Candlelight (gs_usb) firmwares.

<!-- Screenshot: CANable device -->

## Overview

CANable is a popular USB-to-CAN adapter available in two versions:
- **CANable** - Original version with STM32F042
- **CANable Pro** - Enhanced version with STM32F072, isolated CAN transceiver

Both devices support two firmware options that work with WireTAP:

| Firmware | Protocol | WireTAP Profile | Platform Support |
|----------|----------|----------------|------------------|
| **SLCAN** | Serial ASCII | slcan | All (Windows, macOS, Linux) |
| **Candlelight** | gs_usb | gs_usb / SocketCAN | All platforms |

## Choosing a Firmware

### SLCAN Firmware

**Pros:**
- Works out of the box on all platforms
- No driver installation required
- Simple serial interface

**Cons:**
- Lower throughput (ASCII encoding overhead)
- No hardware timestamping
- Limited error frame support

**Best for:** Quick setup, cross-platform use, lower-speed buses

### Candlelight (gs_usb) Firmware

**Pros:**
- Higher throughput (binary protocol)
- Hardware timestamps
- Full error frame support
- Native SocketCAN support on Linux

**Cons:**
- May require driver installation on Windows
- Slightly more complex setup

**Best for:** High-speed capture, Linux integration, professional use

## Firmware Sources

### Official Firmware

The official candleLight firmware is maintained at:
- **Repository:** https://github.com/normaldotcom/candleLight_fw
- **Releases:** Pre-built binaries available in GitHub Releases

This is the recommended source for Candlelight firmware.

### Alternative Firmware (Elmue Fork)

An alternative firmware with additional features and a Windows flashing tool:
- **Website:** https://www.netcult.ch/elmue/CANable%20Firmware%20Update/

This fork includes:
- Windows GUI flashing tool
- Combined SLCAN + Candlelight bootloader
- Additional configuration options

## Flashing Firmware

### Method 1: DFU Mode (Recommended)

The CANable enters DFU (Device Firmware Update) mode when the BOOT jumper is set:

1. **Enter DFU Mode**
   - Disconnect the CANable from USB
   - Set the BOOT jumper (or hold BOOT button on Pro)
   - Connect to USB
   - The device should appear as "STM32 BOOTLOADER"

2. **Flash with dfu-util (Linux/macOS)**
   ```bash
   # Install dfu-util
   # macOS: brew install dfu-util
   # Linux: sudo apt install dfu-util

   # List DFU devices
   dfu-util -l

   # Flash candlelight firmware
   dfu-util -d 0483:df11 -c 1 -i 0 -a 0 -s 0x08000000:leave -D candleLight_fw.bin
   ```

3. **Flash with STM32CubeProgrammer (Windows)**
   - Download STM32CubeProgrammer from ST
   - Connect in DFU mode
   - Select the firmware .bin file
   - Click "Download"

4. **Exit DFU Mode**
   - Disconnect from USB
   - Remove the BOOT jumper
   - Reconnect

### Method 2: Elmue Windows Tool

For Windows users who prefer a GUI:

1. Download the tool from https://www.netcult.ch/elmue/CANable%20Firmware%20Update/
2. Extract the archive
3. Connect CANable in DFU mode (BOOT jumper set)
4. Run the flashing tool
5. Select firmware type (SLCAN or Candlelight)
6. Click Flash
7. Remove BOOT jumper and reconnect

### Method 3: canable-updater (Linux)

A dedicated command-line tool for CANable:

```bash
# Clone the updater
git clone https://github.com/normaldotcom/canable-fw.git
cd canable-fw

# Flash candlelight
./canable-updater -f candlelight.bin

# Flash slcan
./canable-updater -f slcan.bin
```

## Post-Flash Setup

### SLCAN on All Platforms

After flashing SLCAN firmware:

1. The device appears as a serial port:
   - Windows: `COM3` (or similar)
   - macOS: `/dev/tty.usbmodem*`
   - Linux: `/dev/ttyACM0`

2. In WireTAP Settings:
   - Create an **slcan** profile
   - Select the serial port
   - Choose the CAN bitrate

3. No additional setup required

### Candlelight on Linux (SocketCAN)

The gs_usb driver is built into the Linux kernel:

1. Connect the device
2. It appears as a SocketCAN interface:
   ```bash
   ip link show
   # Look for can0 or similar
   ```

3. Bring up the interface:
   ```bash
   sudo ip link set can0 up type can bitrate 500000
   ```

4. In WireTAP Settings:
   - Create a **SocketCAN** profile
   - Enter the interface name (`can0`)

### Candlelight on Windows

1. **Install WinUSB Driver** (if not auto-detected)
   - Download Zadig: https://zadig.akeo.ie/
   - Connect the CANable
   - Run Zadig
   - Select the CANable device
   - Choose WinUSB driver
   - Click "Install Driver"

2. In WireTAP Settings:
   - Create a **gs_usb** profile
   - Select the device from the dropdown
   - Set the bitrate

### Candlelight on macOS

WireTAP uses nusb for direct USB access on macOS:

1. Connect the CANable
2. In WireTAP Settings:
   - Create a **gs_usb** profile
   - Select the device
   - Set the bitrate

No additional driver installation required.

## Verifying the Firmware

### Check SLCAN

```bash
# Linux/macOS - connect at 115200 baud
screen /dev/ttyACM0 115200

# Type 'V' and press Enter - should return version
V
# Response: V1013 (or similar)

# Exit screen with Ctrl+A, then K, then Y
```

### Check Candlelight (Linux)

```bash
# Should show can0 interface
ip link show can0

# Check detailed info
ip -details link show can0
```

### Check in WireTAP

1. Create an appropriate profile (slcan or gs_usb)
2. Open Discovery
3. Select the profile
4. Click Start
5. Status indicator should turn green

## Troubleshooting

### Device Not Detected

**Windows:**
- Check Device Manager for unknown devices
- Try a different USB port
- Use Zadig to install WinUSB driver

**Linux:**
- Check `dmesg` for connection messages
- Verify user is in `dialout` group: `sudo usermod -a -G dialout $USER`
- Log out and back in after group change

**macOS:**
- Check System Information > USB
- Try different USB port or hub

### DFU Mode Not Working

- Ensure BOOT jumper is correctly placed
- Try holding the BOOT button while connecting USB
- Check for damaged jumper pins
- Some clones may have different boot procedures

### SLCAN Communication Errors

- Verify correct serial port selected
- Check baud rate matches (usually 115200)
- Ensure no other software has the port open
- Try disconnecting and reconnecting

### SocketCAN Interface Won't Come Up

```bash
# Check for errors
dmesg | tail -20

# Try bringing down first
sudo ip link set can0 down

# Then up with explicit settings
sudo ip link set can0 up type can bitrate 500000 restart-ms 100
```

## Hardware Termination

CAN buses require 120Ω termination at each end. The CANable:
- **CANable (original):** Has a termination jumper - enable if needed
- **CANable Pro:** Has switchable termination

If you're connecting to an already-terminated bus, leave termination disabled.

## See Also

- [Supported Hardware](Supported-Hardware) - Other compatible devices
- [Settings](Settings#io-profiles) - Creating IO profiles
- [Discovery](Discovery) - Start capturing data
