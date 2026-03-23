<p align="center">
  <img src="https://raw.githubusercontent.com/iceman1010/voclip/master/favicon/android-chrome-192x192.png" alt="voclip icon" width="128">
</p>

# voclip

**Voice to clipboard — speak and paste.**

voclip is a CLI tool that listens to your microphone, streams audio to [AssemblyAI](https://www.assemblyai.com/) for real-time transcription, and copies the final transcript to your clipboard or types it directly at your cursor.

Includes **local wake word detection** — say a custom phrase (e.g., "Computer") and it starts transcribing hands-free. You can also train **command words** that trigger keyboard actions like pressing Enter or Backspace. All detection runs locally, no cloud API needed.

## Quick Start

```bash
# Install
cargo install --git https://github.com/iceman1010/voclip.git

# Set your API key
export ASSEMBLYAI_API_KEY=your_key_here

# Speak and paste
voclip
```

## GUI App

Prefer a graphical interface? Check out [voclip-GUI](https://github.com/iceman1010/voclip-GUI) — a companion desktop app that provides a GUI frontend for voclip.

## Wiki Pages

- [[Installation]] — Build from source, pre-built binaries, platform dependencies
- [[Configuration]] — API key setup, config file, persisting defaults
- [[Usage]] — One-shot mode, keyboard typing, speech models
- [[Wake Word Detection]] — Wake word, command words, training, and always-on mode
- [[Platform Support]] — Linux (X11/Wayland), macOS, Windows specifics
- [[Architecture]] — How voclip works under the hood
