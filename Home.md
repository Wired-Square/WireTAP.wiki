# WireTAP Wiki

WireTAP is a desktop application for CAN bus analysis and signal decoding, built with Tauri, React, and TypeScript.

## What is WireTAP?

WireTAP helps you capture, decode, and analyse CAN bus data from a variety of hardware interfaces and data sources. Whether you're reverse-engineering an automotive network, debugging an embedded system, or developing CAN-based protocols, WireTAP provides the tools you need.

## Key Features

- **Multi-source data capture** - Connect to live CAN hardware or replay historical data from databases and files
- **Signal decoding** - Define frame and signal catalogs in TOML format and decode raw CAN data in real-time
- **Visual catalog editing** - Create and edit signal catalogs with a tree-based UI or raw TOML editing
- **Frame transmission** - Send individual frames or schedule repeating transmissions
- **Analysis tools** - Identify changing bits, analyse message timing, and discover frame patterns
- **Cross-platform** - Runs on Windows, macOS, and Linux

## Getting Started

1. [Download and install WireTAP](Installation)
2. [Set up your hardware](Supported-Hardware)
3. [Configure your first IO profile](Settings#io-profiles)
4. [Start capturing frames](Discovery)

## Wiki Contents

### Apps & Features

| Page | Description |
|------|-------------|
| [Discovery](Discovery) | Capture and explore raw CAN/serial frames |
| [Decoder](Decoder) | Decode signals using catalog definitions |
| [Transmit](Transmit) | Send CAN frames to your network |
| [Query](Query) | Query and replay CAN data from large store databases |
| [Graph](Graph) | Visualise decoded signals as charts, gauges, and lists |
| [Catalog Editor](Catalog-Editor) | Create and edit signal catalogs |
| [Calculator](Calculator) | Binary/hex conversion and analysis tools |
| [Sessions](Sessions) | Monitor and control active IO sessions |
| [Settings](Settings) | Configure profiles, directories, and display options |

### Hardware & Setup

| Page | Description |
|------|-------------|
| [Supported Hardware](Supported-Hardware) | Compatible CAN interfaces and data sources |
| [CANable Setup](CANable-Setup) | Firmware flashing and configuration for CANable devices |
| [WireTAP Server](WireTAP-Server) | Remote CAN capture with Raspberry Pi |

### Reference

| Page | Description |
|------|-------------|
| [Catalog Format](Catalog-Format) | TOML catalog specification and examples |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Quick reference for keyboard navigation |

## Supported Platforms

| Platform | Status |
|----------|--------|
| Windows 10/11 | Supported |
| macOS 12+ | Supported |
| Linux (Ubuntu 22.04+) | Supported |

## Getting Help

- Check the [FAQ](FAQ) for common questions
- Report issues on [GitHub](https://github.com/Wired-Square/WireTAP/issues)
- Join the community discussions

---

*WireTAP is open source software released under the MIT license.*
