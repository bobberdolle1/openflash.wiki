# OpenFlash Wiki

Welcome to the OpenFlash wiki! 🔥

## Quick Links

- [Getting Started](Getting-Started.md)
- [Hardware Setup](Hardware-Setup.md)
- [Supported Chips](Supported-Chips.md)
- [Troubleshooting](Troubleshooting.md)
- [FAQ](FAQ.md)

## What is OpenFlash?

OpenFlash is an open-source toolkit for reading, writing, and analyzing NAND flash memory. It consists of:

1. **Desktop Application** - Cross-platform GUI for controlling operations
2. **Firmware** - Minimal code running on cheap microcontrollers
3. **Core Library** - Shared logic for ECC, chip detection, and analysis
4. **AI Engine** (v1.3+) - Intelligent pattern recognition and data recovery

## Supported Platforms (v1.5+)

| Platform | Price | Speed | WiFi | USB |
|----------|-------|-------|------|-----|
| RP2040 (Pico) | ~$4 | Medium | ❌ | CDC |
| STM32F4 (Black Pill) | ~$5 | Fast | ❌ | OTG |
| ESP32 | ~$4 | Medium | ✅ | UART* |
| STM32F1 (Blue Pill) | ~$2 | Slow | ❌ | CDC |

*ESP32-S2/S3/C3 have native USB

## Key Features

- **Multi-interface support** - Parallel NAND, SPI NAND, eMMC
- **Multi-platform** - RP2040, STM32F1, STM32F4, ESP32
- **WiFi operation** - Wireless dumping with ESP32 (v1.5+)
- **AI-powered analysis** - Pattern detection, anomaly detection, recovery suggestions
- **ECC correction** - Hamming, BCH-4/8/16 for bit error recovery
- **Filesystem detection** - SquashFS, UBIFS, JFFS2, U-Boot, compression formats

## Philosophy

> "Cheap hardware, premium software"

All complex logic runs on your computer, not the microcontroller. This means:
- ✅ Cheap hardware (~$5 for a Raspberry Pi Pico)
- ✅ Easy firmware updates
- ✅ Powerful analysis tools
- ✅ Cross-platform support

## Use Cases

- **Firmware extraction** from routers, IoT devices, game consoles
- **Data recovery** from damaged flash storage
- **Security research** and reverse engineering
- **Embedded development** and debugging
- **Educational purposes** - learn how NAND flash works

## Getting Help

- 📖 Check this wiki
- 💬 [GitHub Discussions](https://github.com/bobberdolle1/openflash/discussions)
- 🐛 [Report bugs](https://github.com/bobberdolle1/openflash/issues)

## Contributing

We welcome contributions! See [CONTRIBUTING.md](https://github.com/bobberdolle1/openflash/blob/main/CONTRIBUTING.md)
