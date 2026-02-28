# Installation

WireTAP is available for Windows, macOS, and Linux. Download the latest release for your platform and follow the instructions below.

## Download

Download the latest release from the [GitHub Releases](https://github.com/Wired-Square/WireTAP/releases) page.

| Platform | File | Notes |
|----------|------|-------|
| Windows | `WireTAP_x.x.x_x64-setup.exe` | Installer |
| Windows | `WireTAP_x.x.x_x64_en-US.msi` | MSI package |
| macOS (Intel) | `WireTAP_x.x.x_x64.dmg` | Disk image |
| macOS (Apple Silicon) | `WireTAP_x.x.x_aarch64.dmg` | Disk image |
| Linux (Debian/Ubuntu) | `WireTAP_x.x.x_amd64.deb` | Debian package |
| Linux (Fedora/RHEL) | `WireTAP_x.x.x_x86_64.rpm` | RPM package |
| Linux (AppImage) | `WireTAP_x.x.x_amd64.AppImage` | Portable |

## Windows

### Using the Installer (.exe)

1. Download `WireTAP_x.x.x_x64-setup.exe`
2. Run the installer
3. Follow the installation wizard
4. Launch WireTAP from the Start Menu

### Using MSI Package

1. Download `WireTAP_x.x.x_x64_en-US.msi`
2. Double-click to install, or use:
   ```powershell
   msiexec /i WireTAP_x.x.x_x64_en-US.msi
   ```
3. Launch from Start Menu

### Driver Installation

Some CAN adapters require drivers:

- **CANable with Candlelight firmware** - May need WinUSB driver via [Zadig](https://zadig.akeo.ie/)
- **Serial devices (SLCAN, GVRET)** - Usually auto-detected, may need manufacturer drivers

See [CANable Setup](CANable-Setup) for detailed driver instructions.

## macOS

### Using the Disk Image (.dmg)

1. Download the appropriate DMG for your Mac:
   - Intel Mac: `WireTAP_x.x.x_x64.dmg`
   - Apple Silicon (M1/M2/M3): `WireTAP_x.x.x_aarch64.dmg`
2. Open the DMG file
3. Drag WireTAP to your Applications folder
4. Eject the disk image

### First Launch

WireTAP is not currently digitally signed, so macOS will block it on first launch. To remove the quarantine flag:

```bash
sudo xattr -dr com.apple.quarantine /Applications/WireTAP.app
```

Then open WireTAP normally from Applications.

Alternatively, if you prefer the GUI approach:

1. Try to open WireTAP - you'll see a warning
2. Go to **System Settings** → **Privacy & Security**
3. Scroll down and click **Open Anyway**
4. Confirm by clicking **Open**


### USB Device Access

WireTAP needs permission to access USB devices:
- When prompted, allow access to USB devices
- For gs_usb devices, no additional drivers are needed

## Linux

### Debian/Ubuntu (.deb)

```bash
# Download the package
wget https://github.com/Wired-Square/WireTAP/releases/download/vX.X.X/WireTAP_x.x.x_amd64.deb

# Install
sudo dpkg -i WireTAP_x.x.x_amd64.deb

# Install any missing dependencies
sudo apt-get install -f
```

### Fedora/RHEL (.rpm)

```bash
# Download the package
wget https://github.com/Wired-Square/WireTAP/releases/download/vX.X.X/WireTAP_x.x.x_x86_64.rpm

# Install
sudo rpm -i WireTAP_x.x.x_x86_64.rpm

# Or with dnf
sudo dnf install WireTAP_x.x.x_x86_64.rpm
```

### AppImage (Portable)

```bash
# Download
wget https://github.com/Wired-Square/WireTAP/releases/download/vX.X.X/WireTAP_x.x.x_amd64.AppImage

# Make executable
chmod +x WireTAP_x.x.x_amd64.AppImage

# Run
./WireTAP_x.x.x_amd64.AppImage
```

### Linux Prerequisites

#### Serial Port Access

Add your user to the `dialout` group for serial device access:

```bash
sudo usermod -a -G dialout $USER
```

Log out and back in for the change to take effect.

#### SocketCAN Setup

For native CAN interfaces, load the kernel modules:

```bash
sudo modprobe can
sudo modprobe can_raw
```

Bring up your CAN interface:

```bash
sudo ip link set can0 up type can bitrate 500000
```

See [Supported Hardware](Supported-Hardware) for more details.

## Building from Source

### Prerequisites

- **Node.js** 18 or later
- **Rust** 1.70 or later
- **System dependencies** (varies by platform)

### Clone and Build

```bash
# Clone the repository
git clone https://github.com/Wired-Square/WireTAP.git
cd WireTAP

# Install dependencies
npm install

# Run in development mode
npm run tauri dev

# Build for production
npm run tauri build
```

### Platform-Specific Dependencies

#### Windows

Install Visual Studio Build Tools with the "Desktop development with C++" workload.

#### macOS

```bash
xcode-select --install
```

#### Linux (Debian/Ubuntu)

```bash
sudo apt install libwebkit2gtk-4.1-dev \
    build-essential \
    curl \
    wget \
    file \
    libxdo-dev \
    libssl-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev
```

#### Linux (Fedora)

```bash
sudo dnf install webkit2gtk4.1-devel \
    openssl-devel \
    curl \
    wget \
    file \
    libxdo-devel \
    libappindicator-gtk3-devel \
    librsvg2-devel
```

## Post-Installation Setup

After installing WireTAP:

1. **Set up directories** - Go to [Settings](Settings#locations) and configure your decoder and dump directories
2. **Configure hardware** - Create an [IO profile](Settings#io-profiles) for your CAN adapter
3. **Flash firmware** (if needed) - See [CANable Setup](CANable-Setup) for adapter preparation

## Updating

WireTAP does not auto-update. To update:

1. Download the latest release from GitHub
2. Install over the existing version (settings are preserved)

## Uninstalling

### Windows

Use **Settings** → **Apps** → **WireTAP** → **Uninstall**

Or via Control Panel → Programs and Features

### macOS

Drag WireTAP from Applications to Trash

### Linux

```bash
# Debian/Ubuntu
sudo apt remove wiretap

# Fedora/RHEL
sudo dnf remove wiretap

# AppImage - just delete the file
rm WireTAP_x.x.x_amd64.AppImage
```

## See Also

- [Supported Hardware](Supported-Hardware) - Compatible CAN interfaces
- [CANable Setup](CANable-Setup) - Firmware and driver setup
- [Settings](Settings) - Initial configuration
