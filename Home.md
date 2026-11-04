> This wiki mirrors [`docs/guide`](https://github.com/Wired-Square/WireTAP/tree/main/docs/guide) in the repository. Edit the guide there; changes here are overwritten.

# WireTAP User Guide

WireTAP is a desktop application for reverse engineering frame-based protocols
such as CAN, CAN FD, Modbus and serial. It captures and decodes traffic from
many hardware interfaces and data sources.

## What is WireTAP?

You can use WireTAP to reverse engineer an automotive network, debug an
embedded system or develop a CAN-based protocol. It captures traffic, decodes
it against a catalogue of frames and signals, and helps you work out what the
bytes mean.

## Key features

- **Multi-source capture**: live CAN hardware, a WireTAP backend's archive,
  CSV files, or an in-memory buffer
- **Signal decoding**: decode frames live against TOML catalogues, which can
  be imported from DBC
- **Catalogue editing**: a tree editor, with raw TOML editing beside it
- **Frame transmission**: send single frames, schedule repeats, or replay
  captured traffic with its original timing
- **Analysis tools**: find changing bits, measure message timing and discover
  frame patterns
- **Cross-platform**: Windows, macOS and Linux

## Getting started

1. [Download and install WireTAP](Installation)
2. [Set up your hardware](Supported-Hardware)
3. [Configure your first IO profile](Settings#io-profiles)
4. [Start capturing frames](Discovery)

## Contents

### Apps

| Page | Description |
|------|-------------|
| [Discovery](Discovery) | Capture and explore raw CAN and serial frames |
| [Decoder](Decoder) | Decode signals using catalogue definitions |
| [Transmit](Transmit) | Send CAN frames to your network |
| [Dashboard](Dashboard) | Show decoded signals as charts, gauges and lists |
| [Query](Query) | Query and replay archived traffic from a WireTAP backend |
| [Catalog Editor](Catalog-Editor) | Create and edit signal catalogues |
| [Calculator](Calculator) | Binary and hex conversion and analysis tools |
| [Sessions](Sessions) | Monitor and control active IO sessions |
| [Settings](Settings) | Configure profiles, directories and display options |

Events, Test Pattern, Rules and Serial have no pages yet.

### Hardware and setup

| Page | Description |
|------|-------------|
| [Supported Hardware](Supported-Hardware) | Compatible CAN interfaces and data sources |
| [CANable Setup](CANable-Setup) | Firmware flashing and configuration for CANable devices |
| [WireTAP Server](WireTAP-Server) | Remote capture and the backend archive |

## Supported platforms

| Platform | Builds |
|----------|--------|
| Windows 10/11 | x64 |
| macOS 13+ | Apple silicon and Intel |
| Linux (Ubuntu 22.04+) | x64 and arm64 |

## Getting help

Report problems and ask questions on
[GitHub Issues](https://github.com/Wired-Square/WireTAP/issues). If you'd like
to contribute, see [CONTRIBUTING.md](https://github.com/Wired-Square/WireTAP/blob/main/CONTRIBUTING.md).

---

*WireTAP is open-source software, released under the MIT licence.*
