# Installation

## Prerequisites

- **Rust** 1.70 or later
- **Cargo** (comes with Rust)

Install Rust:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Methods

### 1. Build from Source (Recommended)

```bash
# Clone the repository
git clone https://github.com/cool0looc/ipcalc.git
cd ipcalc

# Build release version
cargo build --release

# The binary will be at target/release/ipcalc
./target/release/ipcalc --version
```

### 2. Install Globally with Cargo

```bash
git clone https://github.com/cool0looc/ipcalc.git
cd ipcalc
cargo install --path .
```

Then use from anywhere:
```bash
ipcalc subnet 192.168.1.0/24
```

### 3. Download Binary

Download pre-built binaries from the [Releases](https://github.com/cool0looc/ipcalc/releases) page.

#### Linux/macOS
```bash
# Download latest release
wget https://github.com/cool0looc/ipcalc/releases/latest/download/ipcalc-linux-x86_64.tar.gz
tar -xzf ipcalc-linux-x86_64.tar.gz
./ipcalc --version
```

#### Windows
Download the `.exe` file from releases and run directly.

## Verification

After installation, verify it works:

```bash
ipcalc --version
ipcalc --help
ipcalc subnet 192.168.1.0/24
```

## Shell Completion

Generate shell completion scripts:

### Bash
```bash
ipcalc --completions bash > /usr/share/bash-completion/completions/ipcalc
```

### Zsh
```bash
ipcalc --completions zsh > ~/.zfunc/_ipcalc
```

### Fish
```bash
ipcalc --completions fish > ~/.config/fish/completions/ipcalc.fish
```

## Docker

Run in Docker:

```bash
docker build -t ipcalc .
docker run --rm ipcalc subnet 192.168.1.0/24
```
