# FAQ

Frequently Asked Questions about ipcalc.

## General

### Q: What is ipcalc?
ipcalc is a comprehensive IP address calculator written in Rust. It supports IPv4 and IPv6 calculations including subnetting, CIDR operations, VLSM, DHCP planning, and more.

### Q: Is ipcalc free to use?
Yes, ipcalc is open source under the MIT license. You can use, modify, and distribute it freely.

### Q: What Rust version is required?
ipcalc requires Rust 1.70 or later.

---

## Installation

### Q: How do I install ipcalc?
See the [Installation Guide](Installation) for detailed instructions. The quickest method:

```bash
git clone https://github.com/cool0looc/ipcalc.git
cd ipcalc
cargo build --release
```

### Q: Can I use ipcalc on Windows?
Yes. Download the Windows binary from releases, or build from source using Rust on Windows.

### Q: Is there a Docker image?
Not yet, but you can build your own:

```bash
docker build -t ipcalc .
docker run --rm ipcalc subnet 192.168.1.0/24
```

---

## Usage

### Q: What does "IP Range to CIDR" mean?
It converts an IP range (like `192.168.1.1-192.168.1.254`) into CIDR notation (`192.168.1.0/24`). This is useful for firewall rules and network documentation.

### Q: What's the difference between `expand` and `summarize`?
- `expand`: Converts IP RANGE → CIDR blocks
- `summarize`: Merges multiple CIDRs → larger CIDR

### Q: What is VLSM?
Variable Length Subnet Masking (VLSM) allows subnets of different sizes within the same network. `ipcalc vlsm` calculates optimal allocation based on your host requirements.

### Q: How does conflict detection work?
It compares IP ranges of multiple networks and identifies overlaps. Useful for verifying DHCP scopes don't conflict.

### Q: Can I use ipcalc in scripts?
Yes! Use `--format json` or `--format yaml` for machine-readable output:

```bash
ipcalc subnet 192.168.1.0/24 --format json
```

---

## Technical

### Q: Does ipcalc support IPv6?
Yes, ipcalc has full IPv6 support for most operations.

### Q: What's the maximum prefix length?
- IPv4: /0 to /32
- IPv6: /0 to /128

### Q: Can I process multiple IPs at once?
Yes! Most commands accept multiple arguments:

```bash
ipcalc subnet 192.168.1.0/24 10.0.0.0/8 172.16.0.0/12
```

Or use `--file` for batch processing:

```bash
ipcalc subnet --file ips.txt
```

### Q: How accurate are calculations?
ipcalc uses integer-based arithmetic for precise calculations. All core algorithms are well-tested.

---

## Troubleshooting

### Q: Command not found after installation?
Make sure the binary is in your PATH. Either:
1. Use full path: `./target/release/ipcalc`
2. Install globally: `cargo install --path .`
3. Add to PATH: `export PATH=$PATH:$(pwd)/target/release`

### Q: Build fails with errors?
Ensure you have the latest Rust:
```bash
rustup update
cargo update
cargo build --release
```

### Q: Tests failing?
Run tests with verbose output:
```bash
cargo test -- --nocapture
```

---

## Contributing

### Q: How can I contribute?
See [CONTRIBUTING.md](https://github.com/cool0looc/ipcalc/blob/main/CONTRIBUTING.md) for guidelines. Contributions welcome!

### Q: Found a bug?
Please open an issue on [GitHub](https://github.com/cool0looc/ipcalc/issues) with:
- Command used
- Expected vs actual output
- Rust version (`rustc --version`)
