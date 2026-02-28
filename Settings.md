# Settings

The Settings panel lets you configure WireTAP's behaviour, set up IO profiles for your hardware, and manage your catalogs and directories.

<img width="899" height="711" alt="Screenshot 2026-02-28 at 5 12 58 pm" src="https://github.com/user-attachments/assets/5824ab01-d184-4519-9194-f5ee2c4fb60c" />

## Sections

### Locations

Configure where WireTAP stores and reads files:

| Setting | Description |
|---------|-------------|
| **Decoder Directory** | Folder containing your signal catalogs (`.toml` files) |
| **Dump Directory** | Default location for exported data files |
| **Report Directory** | Location for generated reports |

Click **Browse** to select a directory, or enter the path manually.

### Display Settings

Customize how data is shown throughout the application:

#### Frame ID Format

Choose how frame identifiers are displayed:
- `0x1A3` - Hex with 0x prefix (default)
- `1A3` - Hex without prefix
- `419` - Decimal

#### Time Format

Select timestamp display format:
- Human-readable: `12:34:56.789`
- ISO 8601: `2024-01-15T12:34:56.789Z`
- Unix timestamp: `1705322096.789`
- Relative: `+1.234s`

#### Signal Colors

Configure color coding for signal values:
- **Low Priority** - Colour for informational signals
- **Medium Priority** - Colour for operational signals
- **High Priority** - Colour for critical signals

#### Binary Visualisation

Colors for bit displays:
- **Bit 1** - Color for set bits
- **Bit 0** - Color for cleared bits
- **Unused** - Color for padding/unused bits

### IO Profiles

IO profiles define how WireTAP connects to CAN hardware and data sources. Each profile stores the complete configuration for a specific device or connection.

#### Creating a Profile

1. Click **Add Profile**
2. Select the device type (see [Supported Hardware](Supported-Hardware))
3. Enter a descriptive name
4. Configure device-specific settings
5. Click **Save**

#### Profile Types

| Type | Settings |
|------|----------|
| **GVRET USB** | Serial port, baud rate |
| **GVRET TCP** | Host address, port |
| **slcan** | Serial port, CAN bitrate, silent mode |
| **SocketCAN** | Interface name (e.g., `can0`) |
| **gs_usb** | Device selection, bitrate |
| **Serial** | Port, baud, framing, checksum |
| **PostgreSQL** | Host, database, credentials, query |
| **CSV** | File path, column mappings |
| **MQTT** | Broker, topic, credentials |

#### Editing a Profile

1. Select the profile from the list
2. Modify settings as needed
3. Click **Save** to apply changes

#### Default Read Profile

Set which profile is selected by default when opening Discovery or Decoder:
1. Select a profile
2. Click **Set as Default**

The default profile is marked with a star (⭐).

### Catalogs

Manage your signal catalog files:

| Action | Description |
|--------|-------------|
| **Refresh** | Reload catalog list from decoder directory |
| **Set Default** | Choose which catalog loads by default in Decoder |
| **Duplicate** | Create a copy of an existing catalog |
| **Delete** | Remove a catalog file |
| **Open Folder** | Open the decoder directory in your file manager |

### Bookmarks

Manage saved time-range bookmarks:

| Column | Description |
|--------|-------------|
| **Name** | Bookmark label |
| **Profile** | Associated IO profile |
| **Start/End** | Time range boundaries |
| **Actions** | Edit, Delete |

Bookmarks are created in the [Decoder](Decoder) and can be edited or removed here.

### General

Miscellaneous application settings:

| Setting | Description |
|---------|-------------|
| **History Buffer Size** | Maximum frames stored in Discovery history |
| **Default Frame Type** | CAN, Serial, or Modbus when creating new items |
| **Auto-connect on Start** | Connect to default profile when opening panels |

## IO Profile Configuration Details

### GVRET USB

For ESP32-RET, M2RET, or CANDue devices connected via USB:

| Setting | Description |
|---------|-------------|
| **Port** | Serial port (e.g., `COM3`, `/dev/ttyUSB0`) |
| **Baud Rate** | Usually 115200 or auto-detected |

### GVRET TCP

For remote GVRET servers (e.g., [WireTAP Server](WireTAP-Server) on Raspberry Pi):

| Setting | Description |
|---------|-------------|
| **Host** | IP address or hostname |
| **Port** | TCP port (default: 23) |

### slcan

For CANable and similar devices with SLCAN firmware:

| Setting | Description |
|---------|-------------|
| **Port** | Serial port |
| **Bitrate** | CAN bus speed (10K to 1M) |
| **Silent Mode** | Receive-only, no transmit |

See [CANable Setup](CANable-Setup) for firmware instructions.

### SocketCAN (Linux)

For native Linux CAN interfaces:

| Setting | Description |
|---------|-------------|
| **Interface** | Interface name (e.g., `can0`, `vcan0`) |

The interface must be configured before use:
```bash
sudo ip link set can0 up type can bitrate 500000
```

### gs_usb

For Candlelight/gs_usb firmware devices:

| Setting | Description |
|---------|-------------|
| **Device** | Select from detected devices |
| **Bitrate** | CAN bus speed |

See [CANable Setup](CANable-Setup) for firmware instructions.

### Serial Port

For custom serial protocols:

| Setting | Description |
|---------|-------------|
| **Port** | Serial port |
| **Baud Rate** | Communication speed |
| **Data Bits** | 7 or 8 |
| **Parity** | None, Even, Odd |
| **Stop Bits** | 1 or 2 |
| **Framing** | SLIP, Modbus, Delimiter, None |
| **Checksum** | Checksum validation method |

### PostgreSQL

For replaying historical data from a database:

| Setting | Description |
|---------|-------------|
| **Host** | Database server address |
| **Port** | PostgreSQL port (default: 5432) |
| **Database** | Database name |
| **Username** | Login username |
| **Password** | Login password |
| **Query** | SQL query returning frame data |

### CSV File

For replaying data from CSV files:

| Setting | Description |
|---------|-------------|
| **File Path** | Path to CSV file |
| **ID Column** | Column containing frame IDs |
| **Data Column** | Column containing payload data |
| **Time Column** | Column containing timestamps |

## Tips

- Create multiple profiles for different vehicles or test setups
- Use descriptive names like "Car - OBD Port" or "Test Bench - HS CAN"
- The History Buffer Size affects memory usage; adjust based on your system
- Set a default profile to speed up your workflow

## See Also

- [Supported Hardware](Supported-Hardware) - Compatible devices and requirements
- [CANable Setup](CANable-Setup) - Firmware configuration for CANable devices
- [WireTAP Server](WireTAP-Server) - Remote CAN capture setup
