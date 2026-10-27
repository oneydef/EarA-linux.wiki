# EarA for Linux

**EarA** is an unofficial, open-source GTK4 companion for Nothing and CMF earbuds on Linux. It provides battery status, ANC and transparency controls, EQ, gesture mapping, find-my-earbuds, and Bluetooth audio routing through BlueZ and PipeWire/PulseAudio.

> EarA is an independent community project and is not affiliated with Nothing Technology or CMF.

**Current release:** [v0.5.3](https://github.com/oneydef/EarA-linux/releases/tag/v0.5.3) · [Download](https://github.com/oneydef/EarA-linux/releases/latest) · [Interactive demo](https://oneydef.github.io/EarA-linux/)

## Documentation

- [[Installation]] — AppImage, Debian/Ubuntu, RPM, and source installation
- [[Getting Started]] — pair earbuds, connect EarA, and use the GUI or CLI
- [[Supported Devices]] — current Nothing/CMF compatibility matrix
- [[Troubleshooting]] — connection, RFCOMM, PipeWire, and audio-profile fixes
- [[CLI Reference]] — useful commands and examples
- [[Protocol and Architecture]] — how host audio and earbud controls fit together
- [[Contributing]] — report a device, file a bug, or submit a pull request

## Quick start

1. Pair the earbuds in your desktop Bluetooth settings.
2. Take both earbuds out of the case.
3. Start EarA with `eara gui`.
4. Select the earbuds and press **Connect**.

For command-line diagnostics:

```bash
eara doctor
eara --json status
```

Nothing Ear (a) is the reference device. CMF Buds 2 has also been hardware-tested for battery, ANC, preset EQ, and custom EQ. Other models use the same protocol family but may need community confirmation.

## Project links

- [Source code](https://github.com/oneydef/EarA-linux)
- [Releases](https://github.com/oneydef/EarA-linux/releases)
- [Issues](https://github.com/oneydef/EarA-linux/issues)
- [Discussions](https://github.com/oneydef/EarA-linux/discussions)
- [License](https://github.com/oneydef/EarA-linux/blob/main/LICENSE)
