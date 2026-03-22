# Installation

## Prerequisites

- [Rust](https://rustup.rs/) toolchain (for building from source)
- An [AssemblyAI](https://www.assemblyai.com/) API key (free tier available)

### Linux

```bash
# Build dependencies
sudo apt install libasound2-dev pkg-config libssl-dev

# Clipboard support (pick one)
sudo apt install xclip            # X11
sudo apt install wl-clipboard     # Wayland

# Keyboard typing support (for --type and --listen modes, pick one)
sudo apt install xdotool          # X11
sudo apt install wtype            # Wayland
```

### macOS

No extra dependencies. Your terminal will request microphone permission on first run.

### Windows

No extra dependencies.

## Build from Source

```bash
git clone https://github.com/iceman1010/voclip.git
cd voclip
cargo build --release
```

The binary is at `target/release/voclip`. Copy it to a directory in your `$PATH`:

```bash
cp target/release/voclip ~/.local/bin/
```

Or install directly via cargo:

```bash
cargo install --git https://github.com/iceman1010/voclip.git
```

## Pre-built Binaries

Download from [GitHub Releases](https://github.com/iceman1010/voclip/releases):

- **Linux**: Requires GLIBC 2.39+ (Ubuntu 24.04+, Debian 12+, Fedora 40+)
- **macOS**: Universal binary (Intel + Apple Silicon)
- **Windows**: x86_64 binary

> **Note for older Linux distributions**: If you see `GLIBC_2.XX not found`, build from source instead.

## Self-Update

voclip can update itself to the latest release:

```bash
voclip --update
```
