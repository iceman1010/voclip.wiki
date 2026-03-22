# Wake Word Detection

voclip includes local voice pattern detection powered by [rustpotter](https://github.com/GiviMAD/rustpotter). This lets you train a **wake word** (e.g., "Computer") that starts transcription, and **command words** (e.g., "press enter") that trigger keyboard actions — completely hands-free.

All detection runs **entirely on your machine** with no cloud API. Only the transcription phase (triggered by the wake word) uses AssemblyAI. CPU usage while listening is approximately 2%.

## Getting Started

### Step 1: Train Your Wake Word

Record voice samples of your chosen wake word:

```bash
voclip --train-wakeword --wakeword-name "Computer"
```

This will guide you through recording 8 samples. For each sample:
1. Press Enter when ready
2. Say your wake word clearly (a beep confirms recording started)
3. Wait for the stop beep (3 seconds per sample)

**Tips for good training data:**
- Speak at your normal pace and volume
- Vary your tone slightly between samples (don't be robotic)
- Record in the same environment where you'll use it
- 8 samples is the default and works well; you can use more with `--wakeword-samples 12`

### Step 2: Train Command Words (Optional)

Command words trigger keyboard actions instead of transcription. For example, train a "press enter" command:

```bash
voclip --train-command --command-name "press enter" --command-action "key:Return"
```

More examples:

```bash
voclip --train-command --command-name "go back" --command-action "key:BackSpace"
voclip --train-command --command-name "next field" --command-action "key:Tab"
```

Supported keys: `Return`, `BackSpace`, `Tab`, `Escape`, `Space`, `Delete`, `Up`, `Down`, `Left`, `Right`, `Home`, `End`, `PageUp`, `PageDown`.

### Step 3: Test Detection

Verify your voice patterns are being recognized:

```bash
voclip --test-wakeword
```

Say your wake word and command words. Each detection prints the type, name, and score:

```
Testing detection (sensitivity: Medium, Ctrl+C to stop)...
Loaded 2 pattern(s). Say any trained phrase.

  DETECTED [wake word]: "Computer" (score: 0.672)
  DETECTED [command word]: "press enter" (score: 0.583)
```

Press `Ctrl+C` to stop. If detection is unreliable, see [Tuning Sensitivity](#tuning-sensitivity) below.

### Step 4: Run in Listen Mode

Start the always-on hands-free mode:

```bash
voclip --listen
```

The workflow repeats in a loop:
1. Listens for all trained voice patterns (local, no network)
2. **Wake word detected** → plays a beep, connects to AssemblyAI, transcribes your speech, types the text
3. **Command word detected** → plays a beep, presses the configured key
4. Returns to listening

```
Loaded 1 wake word(s) and 1 command word(s):
  Wake word:    "Computer" → transcribe
  Command word: "press enter" → key:Return
Listening... (Ctrl+C to stop)
```

Press `Ctrl+C` to exit listen mode.

## Managing Voice Patterns

### List All Patterns

```bash
voclip --list-wakewords
```

```
Voice patterns:

  Wake word:
    "Computer"           transcribe      (trained)

  Command words:
    "press enter"        key:Return      (trained)
    "go back"            key:BackSpace   (trained)
```

### Remove a Pattern

```bash
voclip --remove-wakeword "press enter"
```

This removes the voice pattern from config and deletes the `.rpw` file.

## Tuning Sensitivity

Use `--wakeword-sensitivity` to adjust detection behavior:

```bash
voclip --listen --wakeword-sensitivity high
voclip --test-wakeword --wakeword-sensitivity low
voclip --listen --wakeword-sensitivity 0.45
```

| Level | Threshold | Behavior |
|-------|-----------|----------|
| `low` | 0.55 | Fewer false positives, may miss some utterances |
| `medium` | 0.40 | Balanced (default) |
| `high` | 0.30 | Catches more, may occasionally false-trigger |
| `0.0–1.0` | custom | Fine-tune with an exact threshold value |

You can also pass a numeric value (e.g., `0.45`) for fine-grained control. Lower values are more sensitive, higher values are stricter.

If you're getting too many false detections, use `low` or a higher number. If it's missing your wake word too often, use `high` or a lower number, or retrain with more samples.

## Retraining

To retrain a voice pattern, simply run the training command again with the same name. It overwrites the existing `.rpw` file.

```bash
# Retrain wake word with more samples
voclip --train-wakeword --wakeword-name "Computer" --wakeword-samples 12

# Retrain a command word
voclip --train-command --command-name "press enter" --command-action "key:Return" --wakeword-samples 12
```

## Training Options

| Flag | Default | Description |
|------|---------|-------------|
| `--wakeword-samples <N>` | 8 | Number of voice samples to record |
| `--wakeword-name <NAME>` | "hey voclip" | Name for the wake word |
| `--command-name <NAME>` | (required) | Name for the command word |
| `--command-action <ACTION>` | (required) | Action in `key:<keyname>` format |

## How It Works

Voice pattern detection uses a technique called **Dynamic Time Warping (DTW)** on **MFCC features** (Mel-Frequency Cepstral Coefficients):

1. During training, your voice samples are converted to MFCC feature vectors and averaged into a reference template
2. During detection, incoming audio is continuously converted to MFCCs and compared against all loaded templates using DTW
3. When the similarity score exceeds the threshold for enough consecutive frames, a detection fires
4. The detection result identifies which pattern matched, allowing different actions per pattern

Each model is under 100 KB and processes each 30ms audio frame in less than 1ms. Multiple patterns can be loaded simultaneously with negligible additional CPU cost.

**Gain normalization** is enabled by default, which helps handle volume differences between your training environment and actual usage.
