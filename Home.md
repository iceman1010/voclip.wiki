# voclip

**Voice to clipboard — speak and paste.**

voclip is a CLI tool that listens to your microphone, streams audio to [AssemblyAI](https://www.assemblyai.com/) for real-time transcription, and copies the final transcript to your clipboard or types it directly at your cursor.

Includes **local wake word detection** — say a custom phrase (e.g., "hey voclip") and it starts transcribing hands-free, no cloud API needed for detection.

## Quick Start

```bash
# Install
cargo install --git https://github.com/iceman1010/voclip.git

# Set your API key
export ASSEMBLYAI_API_KEY=your_key_here

# Speak and paste
voclip
```

## Wiki Pages

- [[Installation]] — Build from source, pre-built binaries, platform dependencies
- [[Configuration]] — API key setup, config file, persisting defaults
- [[Usage]] — One-shot mode, keyboard typing, speech models
- [[Wake Word Detection]] — Train, test, and use always-on hands-free mode
- [[Platform Support]] — Linux (X11/Wayland), macOS, Windows specifics
- [[Architecture]] — How voclip works under the hood
