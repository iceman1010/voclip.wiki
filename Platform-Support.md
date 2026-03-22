# Platform Support

## Overview

| Platform | Audio | Clipboard | Keyboard Typing | Notes |
|----------|-------|-----------|-----------------|-------|
| Linux (X11) | ALSA | xclip / xsel | xdotool / enigo | Needs `libasound2-dev` to build |
| Linux (Wayland) | ALSA | wl-clipboard | wtype / ydotool / enigo | Needs `libasound2-dev` to build |
| macOS | CoreAudio | pbcopy | enigo | Grant mic permission on first run |
| Windows | WASAPI | Native | enigo | Works out of the box |

## Linux

### Build Dependencies

```bash
sudo apt install libasound2-dev pkg-config libssl-dev
```

### Clipboard (for default mode)

voclip tries platform-native CLI tools first, falling back to the [arboard](https://github.com/1Password/arboard) crate:

**X11:**
```bash
sudo apt install xclip
# or: sudo apt install xsel
```

**Wayland:**
```bash
sudo apt install wl-clipboard
```

voclip warns at startup if the appropriate tool is missing.

### Keyboard Typing (for `--type` and `--listen`)

voclip tries platform-native CLI tools first, falling back to the [enigo](https://github.com/enigo-rs/enigo) crate:

**X11:**
```bash
sudo apt install xdotool
```

**Wayland:**
```bash
sudo apt install wtype
# or: sudo apt install ydotool
```

> **Note:** Wayland's security model intentionally restricts input injection. `wtype` or `ydotool` (uinput-based) is required for reliable keyboard typing. The enigo fallback has experimental Wayland support.

### Display Server Detection

voclip auto-detects your display server via the `WAYLAND_DISPLAY` and `DISPLAY` environment variables and selects the appropriate tools.

### PID Lock

voclip prevents multiple simultaneous instances using a PID lock file at the runtime directory (e.g., `/run/user/1000/voclip.pid`). Stale locks from crashed processes are automatically cleaned up.

## macOS

No extra dependencies are needed. The system provides:
- **CoreAudio** for microphone access
- **pbcopy/pbpaste** for clipboard
- **enigo** for keyboard typing

On first run, macOS will prompt you to grant microphone permission to your terminal application.

## Windows

No extra dependencies. Windows provides:
- **WASAPI** for audio capture
- **Native clipboard** via the Win32 API
- **enigo** for keyboard typing

## Hotkey / Wrapper Script

For hands-free usage, you can bind voclip to a global hotkey. A wrapper script ensures the correct environment is set:

```bash
#!/bin/bash
export XDG_RUNTIME_DIR=/run/user/1000
export PULSE_SERVER=unix:/run/user/1000/pulse/native
setsid /home/user/.cargo/bin/voclip "$@" > ~/.voclip.log 2>&1 &
```

The `"$@"` forwards any flags (e.g., `--type`, `--listen`) to voclip.

See the [installer documentation](https://github.com/iceman1010/voclip/tree/master/install) for automated hotkey setup.
