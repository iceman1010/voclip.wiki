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
  --listen                        Always-on wake word mode (output is always typed)
  --train-wakeword                Record voice samples and build a wake word file
  --test-wakeword                 Test/debug wake word detection
  --wakeword-name <PHRASE>        Set/save wake word label (cosmetic, default: "hey voclip")
  --wakeword-samples <N>          Number of training samples (default: 8)
  --wakeword-sensitivity <LEVEL>  Detection sensitivity: low, medium, high, or a number (default: medium)
  --list-models                   List available speech models
  --set-default-model <MODEL>     Save default speech model to config
  --set-default-timeout <SECS>    Save default timeout to config
  --set-default-output <MODE>     Save default output mode (clipboard or type)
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

To make this the default:

```bash
voclip --set-default-output type
```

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

## Keyboard Shortcut

See the [installer documentation](https://github.com/iceman1010/voclip/tree/master/install) for setting up a global hotkey to trigger voclip.

Press `Ctrl+C` at any time to stop a running session.
