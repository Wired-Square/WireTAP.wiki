# WireTAP Server

WireTAP Server is a GVRET-compatible TCP server that bridges Linux SocketCAN interfaces to TCP clients, enabling remote CAN capture from devices like Raspberry Pi.

<!-- Screenshot: Raspberry Pi with CAN HAT -->

## Overview

Deploy WireTAP Server on a Raspberry Pi or any Linux system with CAN hardware to:
- Stream live CAN data to the WireTAP desktop app over the network
- Log frames to PostgreSQL for historical analysis
- Support multiple CAN interfaces and CAN FD

## Features

- **GVRET Protocol** - Compatible with SavvyCAN and WireTAP
- **Multi-bus Support** - Bridge multiple CAN interfaces simultaneously
- **PostgreSQL Ingest** - Batch-insert frames for time-series analysis
- **CAN FD Support** - Handle payloads up to 64 bytes
- **Kernel Timestamps** - Accurate frame timing via SO_TIMESTAMP

## Hardware Requirements

- **Computer:** Raspberry Pi (any model), or Linux system
- **CAN Interface:** USB adapter or HAT/SPI board

### Supported CAN Hardware

| Type | Examples |
|------|----------|
| **USB** | CANable, CANable Pro, PEAK PCAN-USB |
| **HAT/SPI** | Waveshare RS485 CAN HAT, PiCAN, MCP2515-based boards |

## Quick Start

### 1. Install Dependencies

```bash
# System packages
sudo apt update
sudo apt install -y python3 python3-pip can-utils

# Python packages (in wiretap-server directory)
pip3 install -r requirements.txt
```

### 2. Configure the CAN Interface

#### USB Adapters (CANable, etc.)

```bash
# Bring up interface at 500 kbps
sudo ip link set can0 up type can bitrate 500000

# Verify
ip -details link show can0
```

#### SPI/HAT Adapters (MCP2515)

Add to `/boot/firmware/config.txt`:
```ini
dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
dtoverlay=spi-bcm2835-overlay
```

Then reboot and bring up:
```bash
sudo reboot
sudo ip link set can0 up type can bitrate 500000
```

#### CAN FD Interfaces

```bash
sudo ip link set can0 up type can bitrate 500000 dbitrate 2000000 fd on
```

#### Verify with candump

```bash
candump can0
```

You should see frames like:
```
can0  7DF   [8]  02 01 00 00 00 00 00 00
can0  7E8   [8]  06 41 00 BE 3F A8 13 00
```

### 3. Configure wiretap-server

Copy and edit the config:
```bash
cp wiretap-server.toml my-config.toml
nano my-config.toml
```

Key settings:
```toml
[server]
iface = "can0"          # CAN interface(s), comma-separated
host = "0.0.0.0"        # Listen on all interfaces
port = 2323             # TCP port (23 requires root)
can_fd = false          # Set true for CAN FD

[postgres]
enable = false          # Set true for database logging
dsn = "postgresql://wiretap:password@localhost:5432/wiretap"
```

### 4. Run the Server

```bash
# Basic usage
./wiretap-server.py -C my-config.toml

# With console echo for debugging
./wiretap-server.py -C my-config.toml --echo

# Multiple interfaces
./wiretap-server.py -C my-config.toml --iface can0,can1
```

Press `Ctrl+C` to stop.

## Automatic Startup (systemd)

### 1. Install Service Files

```bash
# Copy service files
sudo cp wiretap-server.service /etc/systemd/system/
sudo cp can-interface.service /etc/systemd/system/

# Edit to match your setup
sudo nano /etc/systemd/system/wiretap-server.service
```

### 2. Enable Services

```bash
sudo systemctl daemon-reload
sudo systemctl enable can-interface.service
sudo systemctl enable wiretap-server.service
sudo systemctl start can-interface.service
sudo systemctl start wiretap-server.service
```

### 3. Check Status

```bash
sudo systemctl status wiretap-server.service
sudo journalctl -u wiretap-server.service -f
```

## Connecting from WireTAP Desktop

1. Open WireTAP Settings
2. Create a new IO Profile:
   - **Type:** GVRET TCP
   - **Host:** Raspberry Pi IP address (e.g., `192.168.1.100`)
   - **Port:** `2323`
3. Open Discovery or Decoder and select the profile
4. Click Start to begin streaming

## PostgreSQL Setup (Optional)

Enable database logging to store frames for historical analysis.

### Install PostgreSQL

```bash
sudo apt install -y postgresql postgresql-contrib
```

### Create Database

```bash
sudo -u postgres psql
```

```sql
CREATE USER wiretap WITH PASSWORD 'your-secure-password';
CREATE DATABASE wiretap OWNER wiretap;
\q
```

### Initialise Schema

```bash
sudo -u postgres psql -d wiretap -f init_schema.sql
```

### Configure Server

Update config:
```toml
[postgres]
enable = true
dsn = "postgresql://wiretap:your-secure-password@localhost:5432/wiretap"
batch_size = 1000
flush_interval = 0.25
```

## Troubleshooting

### No CAN Interface Found

```bash
# Check interface
ip link show type can

# Load kernel modules
sudo modprobe can
sudo modprobe can_raw
sudo modprobe gs_usb  # For USB adapters
```

### Permission Denied on Port 23

Use a high port (2323) or grant capabilities:
```bash
sudo setcap cap_net_bind_service=+ep /usr/bin/python3
```

### Connection Refused from WireTAP

```bash
# Check server status
sudo systemctl status wiretap-server.service

# Check port
sudo ss -tlnp | grep 2323

# Check firewall
sudo ufw allow 2323/tcp
```

## Command Line Reference

```
./wiretap-server.py [-h] [-C CONFIG] [--iface IFACE] [--host HOST]
                   [--port PORT] [--echo] [--can-fd] [--pg-enable]
                   [--pg-dsn DSN] [--log-level LEVEL]
```

| Option | Description |
|--------|-------------|
| `-C CONFIG` | Path to TOML config file |
| `--iface` | CAN interface(s), comma-separated |
| `--host` | TCP listen address |
| `--port` | TCP listen port |
| `--echo` | Echo frames to console |
| `--can-fd` | Enable CAN FD support |
| `--pg-enable` | Enable PostgreSQL ingest |
| `--log-level` | DEBUG, INFO, WARNING, ERROR |

## See Also

- [Supported Hardware](Supported-Hardware) - Compatible CAN interfaces
- [Settings](Settings#gvret-tcp) - Creating GVRET TCP profiles
- [Discovery](Discovery) - Start capturing data
