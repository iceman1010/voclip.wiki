# Architecture

## Project Structure

```
src/
├── main.rs           # Entry point, CLI dispatch, PID lock
├── config.rs         # CLI args (clap), config file, settings resolution
├── error.rs          # VoclipError enum (thiserror)
├── audio_capture.rs  # Microphone input via cpal
├── websocket.rs      # AssemblyAI WebSocket streaming
├── token.rs          # API token fetching
├── clipboard.rs      # Cross-platform clipboard (CLI tools + arboard fallback)
├── keyboard.rs       # Keyboard typing (CLI tools + enigo fallback)
├── beep.rs           # Audio feedback tones (start/stop/error)
├── resample.rs       # Linear interpolation resampler (device rate → 16kHz)
├── speech_model.rs   # Speech model enum and metadata
├── update.rs         # Self-update via GitHub releases
└── wakeword.rs       # Wake word detection and training (rustpotter)
```

## One-Shot Mode Pipeline

```
[CLI Args + Config File] → Config
         │
         ▼
[AssemblyAI Auth] → temporary token
         │
         ▼
[cpal Microphone] → mpsc channel → [Resampler 48kHz→16kHz] → [WebSocket sender]
                                                                      │
                                                               [AssemblyAI WS]
                                                                      │
                                                              [WebSocket receiver]
                                                                      │
                                                                 transcript
                                                                      │
                                                    ┌─────────────────┤
                                                    ▼                 ▼
                                              [Clipboard]      [Keyboard Type]
```

## Listen Mode Pipeline

```
voclip --listen
  │
  ├─ DETECTION PHASE (loop)
  │   [cpal Microphone] → mpsc → [buffer] → [rustpotter.process_samples()]
  │                                                │
  │                                          Some(detection)
  │                                                ▼
  ├─ TRANSCRIPTION PHASE
  │   [beep] → [auth] → [new cpal Microphone] → mpsc → [resample] → [AssemblyAI WS]
  │                                                                        │
  │                                                                   transcript
  │                                                                        ▼
  │                                                               [Keyboard Type]
  │                                                                    [beep]
  │                                                                       │
  └──────────────────── back to DETECTION PHASE ◄─────────────────────────┘
```

The audio capture is dropped and recreated between phases. This avoids complex channel routing and the ~10-50ms mic re-initialization gap is imperceptible.

## Key Design Decisions

### Audio Format
- cpal captures at the device's native sample rate (typically 48kHz) in mono i16
- Audio is resampled to 16kHz for both AssemblyAI (WebSocket) and rustpotter (wake word detection)
- The `Resampler` uses stateful linear interpolation to avoid boundary discontinuities across chunks

### Async Runtime
- `tokio` multi-threaded runtime with `#[tokio::main]`
- Audio chunks flow through `tokio::sync::mpsc` channels (capacity: 50)
- WebSocket send/receive run as concurrent `tokio::spawn` tasks joined with `tokio::select!`
- Ctrl+C handled via `tokio::signal::ctrl_c()`

### Platform Abstraction
Both clipboard and keyboard modules follow the same pattern:
1. Try platform-native CLI tools first (they persist after process exit and handle platform quirks)
2. Fall back to a Rust crate (`arboard` for clipboard, `enigo` for keyboard)

### Wake Word Detection
- rustpotter runs synchronously but processes each 30ms frame in <1ms, so it's called inline in the async loop
- Gain normalization is enabled to handle volume differences between training and usage
- Sensitivity presets (low/medium/high) adjust threshold, min_scores, and eager mode

### Error Handling
All fallible operations return `Result<T, VoclipError>`. The `VoclipError` enum uses `thiserror` for derive macros. Errors in `main()` trigger an error beep before printing and exiting.

## Dependencies

| Crate | Purpose |
|-------|---------|
| `tokio` | Async runtime, channels, signals, timers |
| `clap` | CLI argument parsing (derive macros) |
| `cpal` | Cross-platform audio capture |
| `tokio-tungstenite` | WebSocket client |
| `reqwest` | HTTP client (token fetch) |
| `arboard` | Clipboard (fallback) |
| `enigo` | Keyboard simulation (fallback) |
| `rodio` | Audio playback (beeps) |
| `rustpotter` | Wake word detection and training |
| `serde` / `toml` | Config file serialization |
| `self_update` | GitHub release self-update |
| `thiserror` | Error enum derive |
