# Configuration

## API Key

voclip requires an [AssemblyAI](https://www.assemblyai.com/) API key for speech transcription. Wake word detection runs locally and does not need an API key.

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

## Config File

voclip stores persistent settings in `~/.config/voclip/config.toml`. You don't need to edit this file directly — use the `--set-default-*` flags instead.

Example config file:

```toml
default_model = "u3-rt-pro"
default_timeout = 5
default_output = "type"
wakeword_name = "Computer"
```

### Persisting Defaults

```bash
# Set default speech model
voclip --set-default-model english

# Set default silence timeout
voclip --set-default-timeout 5

# Set default output mode (clipboard or type)
voclip --set-default-output type

# Set wake word display name (cosmetic label shown in detection logs)
voclip --wakeword-name Computer
```

These values are saved to the config file and used when the corresponding CLI flag is not provided.

### Resolution Order

Settings are resolved in this order (first match wins):

1. CLI flag (e.g., `--timeout 5`)
2. Config file (`~/.config/voclip/config.toml`)
3. Built-in default

## Wake Word File

The trained wake word is stored at `~/.config/voclip/wakeword.rpw`. See [[Wake Word Detection]] for details.
