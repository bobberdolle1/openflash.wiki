# Getting Started

This guide will help you get OpenFlash up and running.

## Prerequisites

### Software
- Windows 10/11, macOS 10.15+, or Linux
- No additional drivers needed (uses native USB)

### Hardware (choose one)
- **Raspberry Pi Pico** (RP2040) - Recommended, ~$4
- **STM32F4 Black Pill** (STM32F411) - Fastest, ~$5 (v1.5+)
- **ESP32** - Wireless operation, ~$4 (v1.5+)
- **STM32F1 Blue Pill** (STM32F103) - Budget option, ~$2

### Flash Memory (supported types)
- **Parallel NAND** - Any ONFI-compliant chip, 8-bit data bus, 3.3V
- **SPI NAND** (v1.1+) - GigaDevice, Winbond, Macronix, Micron, Toshiba, XTX
- **eMMC** (v1.2+) - Samsung, Micron, SanDisk, Toshiba, Kingston

## Installation

### Option 1: Download Release (Recommended)

1. Go to [Releases](https://github.com/openflash/openflash/releases)
2. Download the installer for your OS:
   - Windows: `OpenFlash-x.x.x-setup.exe`
   - macOS: `OpenFlash-x.x.x.dmg`
   - Linux: `OpenFlash-x.x.x.AppImage` or `.deb`
3. Install and run

### Option 2: Build from Source

```bash
# Prerequisites
# - Rust 1.70+
# - Node.js 18+
# - Tauri prerequisites (see tauri.app)

git clone https://github.com/openflash/openflash.git
cd openflash/openflash/gui
npm install
cargo tauri build
```

## First Run (Without Hardware)

OpenFlash includes a mock device for testing:

1. Launch OpenFlash
2. Click **"Mock"** button
3. Click **"Scan"** - you'll see "OpenFlash Mock Device"
4. Click **"Connect"**
5. Click **"Dump NAND"**
6. Explore the tabs: Hex View, Bitmap, Analysis, **AI**

## AI Analysis (v1.3+)

The new AI tab provides intelligent analysis of your dumps:

1. Load or dump data
2. Click the **"🤖 AI"** tab
3. View automatic analysis:
   - **Patterns** - Encrypted, compressed, executable, text regions
   - **Issues** - Bad blocks, bit errors, truncation warnings
   - **Recovery** - Suggested actions with success probability
   - **Tips** - Chip-specific recommendations

## Advanced Write Operations (v1.7+)

OpenFlash v1.7 adds full chip programming capabilities:

### Full Chip Programming
- Write entire chip with automatic verification
- Configurable retry count on failures
- Progress tracking with ETA

### Bad Block Management
- Automatic detection of factory bad blocks
- Runtime bad block tracking (erase/program failures)
- Transparent remapping to spare blocks
- Bad block table persistence

### Wear Leveling
- Per-block erase count tracking
- Remaining chip life estimation
- Hot/cold block identification
- Wear distribution statistics

### Incremental Backup
- Track only changed blocks since last backup
- Full and incremental backup chains
- Block-level checksums for change detection

### Chip Cloning
- Clone between compatible chips
- Three modes: Exact, Skip Bad Blocks, Wear-Aware
- Automatic block mapping with bad block handling

## Flashing Firmware

### Raspberry Pi Pico (RP2040)

1. Download `openflash-rp2040.uf2` from Releases
2. Hold BOOTSEL button on Pico
3. Connect USB while holding button
4. Pico appears as USB drive
5. Copy `.uf2` file to the drive
6. Pico reboots automatically

### STM32F4 (Black Pill) — v1.5+

1. Download `openflash-stm32f4.bin` from Releases
2. Flash using one of:
   - **DFU**: Hold BOOT0, connect USB, use `dfu-util`
   - **ST-Link**: Use `st-flash` or STM32CubeProgrammer
   - **probe-rs**: `probe-rs run --chip STM32F411CEUx`

### ESP32 — v1.5+

1. Download `openflash-esp32.bin` from Releases
2. Install `espflash`: `cargo install espflash`
3. Flash: `espflash flash openflash-esp32.bin`
4. For WiFi mode: connect to "OpenFlash-XXXX" AP

### STM32F103 (Blue Pill)

1. Download `openflash-stm32f1.bin` from Releases
2. Use ST-Link or USB-Serial adapter
3. Flash using `st-flash` or STM32CubeProgrammer

## Wiring

See [Hardware Setup](Hardware-Setup.md) for detailed pinout diagrams.

## Next Steps

- [Hardware Setup](Hardware-Setup.md) - Wire up your NAND chip
- [Supported Chips](Supported-Chips.md) - Check if your chip is supported
- [Troubleshooting](Troubleshooting.md) - Common issues and solutions

## Scripting & Automation (v1.8+)

OpenFlash v1.8 adds powerful scripting and automation capabilities.

### Command-Line Interface (CLI)

Install the CLI tool and use OpenFlash from terminal:

```bash
# Scan for devices
openflash scan

# Detect connected chip
openflash detect

# Read full chip to file
openflash read -o dump.bin

# Write firmware with verification
openflash write -i firmware.bin --verify

# AI analysis with report export
openflash analyze dump.bin -o report.md

# Compare two dumps
openflash compare old.bin new.bin

# Batch processing
openflash batch jobs.toml

# List supported chips
openflash chips --interface spi-nand

# JSON output for scripting
openflash detect -f json
```

### Python API (pyopenflash)

Install the Python package:

```bash
pip install pyopenflash
```

Use in your scripts:

```python
import openflash

# Connect to device
device = openflash.connect()

# Detect chip
chip = device.detect()
print(f"Found: {chip.manufacturer} {chip.model} ({chip.capacity // 1024 // 1024}MB)")

# Read full dump
dump = device.read_full()
dump.save("dump.bin")

# AI analysis
analysis = openflash.ai.analyze(dump)
print(f"Quality: {analysis.quality_score:.0%}")
print(f"Patterns found: {len(analysis.patterns)}")

# Export report
analysis.export_report("report.md")

# Batch processing
batch = openflash.Batch()
read_id = batch.add_read("Read chip", "dump.bin")
analyze_id = batch.add_analyze("Analyze", read_id)
batch.add_report("Report", "report.md", analyze_id)
results = batch.run(device)
```

### Batch Processing

Create a TOML file for batch jobs:

```toml
# jobs.toml
[[jobs]]
name = "Read chip"
type = "read"
output = "dump.bin"

[[jobs]]
name = "Analyze dump"
type = "analyze"
depends_on = ["Read chip"]

[[jobs]]
name = "Export report"
type = "report"
output = "report.md"
depends_on = ["Analyze dump"]
```

Run with: `openflash batch jobs.toml`

### CI/CD Integration

Use OpenFlash in your CI pipelines:

```yaml
# GitHub Actions example
- name: Flash firmware
  run: |
    openflash write -i firmware.bin --verify
    openflash read -o verify.bin
    openflash compare firmware.bin verify.bin
```
