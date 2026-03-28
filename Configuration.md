# Configuration

## API Key

voclip requires an [AssemblyAI](https://www.assemblyai.com/) API key for speech transcription. Wake word and command word detection runs locally and does not need an API key.

### Linux / macOS

Add to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
export ASSEMBLYAI_API_KEY=your_key_here
```

Then reload your shell (`source ~/.bashrc`) or open a new terminal.

### Windows (Command Prompt)

```cmd
setx ASSEMBLYAI_API_KEY your_key_here
```

Open a new Command Prompt window after running this.

### Windows (PowerShell)

```powershell
[System.Environment]::SetEnvironmentVariable("ASSEMBLYAI_API_KEY", "your_key_here", "User")
```

Open a new PowerShell window after running this.

### Alternative: .env file (all platforms)

Create a `.env` file in the directory you run voclip from, or at `~/.config/voclip/.env`:

```
ASSEMBLYAI_API_KEY=your_key_here
```

### Using --apikey (interactive)

You can also set or update your API key interactively using the `--apikey` flag:

```bash
voclip --apikey
```

This will:
1. Check if an API key already exists
2. Prompt for confirmation (whether setting a new key or overwriting an existing one)
3. Ask you to enter your API key
4. Save it to `~/.config/voclip/.env`

Works on Linux, macOS, and Windows.

## Config File

voclip stores persistent settings in `~/.config/voclip/config.toml`. You don't need to edit this file directly — use the CLI flags instead.

Example config file:

```toml
default_model = "u3-rt-pro"
default_timeout = 5
wakeword_sensitivity = "medium"

[[voice_pattern]]
name = "Computer"
action = "transcribe"

[[voice_pattern]]
name = "press enter"
action = "key:Return"
```

### Persisting Defaults

```bash
# Set default speech model
voclip --set-default-model english

# Set default silence timeout
voclip --set-default-timeout 5

# Set wake word name (saved to config)
voclip --wakeword-name Computer
```

These values are saved to the config file and used when the corresponding CLI flag is not provided.

### Resolution Order

Settings are resolved in this order (first match wins):

1. CLI flag (e.g., `--timeout 5`)
2. Config file (`~/.config/voclip/config.toml`)
3. Built-in default

## Voice Pattern Files

Trained voice patterns (wake word and command words) are stored as `.rpw` files:

```
~/.config/voclip/voice_patterns/computer.rpw
~/.config/voclip/voice_patterns/press_enter.rpw
```

Legacy single-wakeword files at `~/.config/voclip/wakeword.rpw` are automatically detected and used for backward compatibility.

See [[Wake Word Detection]] for training and usage details.
