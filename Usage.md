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

## Keyboard Shortcut

See the [installer documentation](https://github.com/iceman1010/voclip/tree/master/install) for setting up a global hotkey to trigger voclip.

Press `Ctrl+C` at any time to stop a running session.
