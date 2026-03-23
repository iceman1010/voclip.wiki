# Usage

## One-Shot Mode (Default)

Run `voclip`, speak, and the transcript is copied to your clipboard:

```bash
voclip
```

```
Authenticating...
Listening... (speak, then wait 3s silence to finish, or Ctrl+C)
Session started.
Hello, this is a test of voice to clipboard.
Copied to clipboard: Hello, this is a test of voice to clipboard.
```

Audio feedback beeps indicate when recording starts (rising tone) and stops (falling tone).

## CLI Reference

```
voclip [OPTIONS]

Options:
  --timeout <SECONDS>             Silence timeout in seconds (default: 3)
  --model <MODEL>                 Speech model (u3-rt-pro, english, multilingual, whisper-rt)
  --delay <SECONDS>               Delay before recording starts (default: 1)
  --type                          Type text via keyboard instead of copying to clipboard
  --listen                        Always-on mode with wake word and command word detection
  --train-wakeword                Train the wake word (triggers transcription)
  --train-command                 Train a command word (triggers a key press action)
  --test-wakeword                 Test/debug detection of all trained voice patterns
  --wakeword-name <NAME>          Name for the wake word (used with --train-wakeword)
  --command-name <NAME>           Name for the command word (used with --train-command)
  --command-action <ACTION>       Action for the command word: "key:<keyname>" (used with --train-command)
  --wakeword-samples <N>          Number of training samples (default: 8)
  --wakeword-sensitivity <LEVEL>  Detection sensitivity: low, medium, high, or a number (default: medium)
  --list-wakewords                List all configured wake word and command words
  --remove-wakeword <NAME>        Remove a trained voice pattern by name
  --list-devices                  List available audio input devices
  --audio-device <NAME>           Audio input device (substring match, saved to config)
  --list-models                   List available speech models
  --set-default-model <MODEL>     Save default speech model to config
  --set-default-timeout <SECS>    Save default timeout to config
  --update                        Check for updates and self-update
  --version                       Print version
  -h, --help                      Print help
```

## Keyboard Typing Mode

Instead of copying to clipboard, voclip can type the transcript directly at your cursor position:

```bash
voclip --type
```

This uses platform-native tools (`xdotool` on X11, `wtype` on Wayland) with the [enigo](https://github.com/enigo-rs/enigo) crate as a cross-platform fallback.

## Speech Models

voclip supports multiple AssemblyAI speech models:

```bash
# List all available models
voclip --list-models

# Use a specific model for one run
voclip --model english

# Set a default model
voclip --set-default-model english
```

## Examples

```bash
# Default: auto-detect language, 3s silence timeout, clipboard output
voclip

# Type directly instead of clipboard
voclip --type

# Quick dictation with short silence timeout
voclip --timeout 2

# Use English-only model for better accuracy
voclip --model english

# Add a 3-second delay before recording starts
voclip --delay 3
```

## Listen Mode (Always-On)

Listen mode is a completely different operating mode from one-shot. Instead of running once and exiting, voclip stays running in the background and continuously listens for trained voice patterns using local on-device detection (no network required).

When a **wake word** is detected, voclip connects to AssemblyAI, transcribes your speech, and types the text at your cursor. When a **command word** is detected, it presses a configured key. Then it returns to listening — hands-free, in a loop.

```bash
voclip --listen
```

```
● Listening... (Ctrl+C to stop)

✓ Wake word detected: "Computer" (score: 0.672)
Authenticating...
Connecting...
● Listening... (speak, then wait 3s silence to finish)
Hello, this is a test.
✓ Typed: Hello, this is a test.

● Listening...
```

Before using listen mode, you need to train at least one wake word. See the **[[Wake Word Detection]]** page for the full guide on training wake words, command words, tuning sensitivity, and managing voice patterns.

**Quick start:**

```bash
# Step 1: Train a wake word
voclip --train-wakeword --wakeword-name "Computer"

# Step 2: (Optional) Train a command word
voclip --train-command --command-name "press enter" --command-action "key:Return"

# Step 3: Test your patterns work
voclip --test-wakeword

# Step 4: Start listening
voclip --listen
```

## Audio Device Selection

By default voclip uses your system's default microphone. To use a specific audio input device:

```bash
# List available devices
voclip --list-devices

# Use a specific device for one run
voclip --listen --audio-device "USB Microphone"

# Save a default device to config
voclip --audio-device "USB Microphone"
```

The `--audio-device` flag uses case-insensitive substring matching, so `"usb"` would match a device named "USB Microphone".

## Keyboard Shortcut

See the [installer documentation](https://github.com/iceman1010/voclip/tree/master/install) for setting up a global hotkey to trigger voclip.

Press `Ctrl+C` at any time to stop a running session.
