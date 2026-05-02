# Home

Welcome to the ipcalc wiki!

## What is ipcalc?

**ipcalc** is a powerful, feature-rich IP address calculator written in Rust. It provides comprehensive tools for IPv4 and IPv6 network calculations, subnet planning, and DHCP scope management.

## Quick Links

- [Installation Guide](Installation) - How to install ipcalc
- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Command Reference](Commands) - Complete list of all commands
- [Examples](Examples) - Real-world usage examples
- [FAQ](FAQ) - Frequently asked questions

## Features

- 🌐 **IPv4 & IPv6 Support** - Full support for both protocols
- 📊 **15+ Commands** - Comprehensive calculation tools
- 📁 **Multiple Output Formats** - JSON, YAML, CSV support
- 🔄 **CIDR Aggregation** - Merge multiple CIDR blocks
- 📈 **VLSM Calculator** - Variable length subnet masking
- 🔍 **Conflict Detection** - Find IP overlaps
- 🎯 **DHCP Planning** - Scope and reservation planning
- 🌲 **Network Visualization** - ASCII tree diagrams

## Getting Started

```bash
# Install from source
git clone https://github.com/cool0looc/ipcalc.git
cd ipcalc
cargo build --release

# Basic usage
./target/release/ipcalc subnet 192.168.1.0/24
```

## License

MIT License - see [LICENSE](https://github.com/cool0looc/ipcalc/blob/main/LICENSE)
