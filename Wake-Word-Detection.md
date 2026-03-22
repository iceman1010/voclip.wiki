# Wake Word Detection

voclip includes local wake word detection powered by [rustpotter](https://github.com/GiviMAD/rustpotter). This lets you say a custom phrase (e.g., "hey voclip") and have it automatically start transcribing — completely hands-free.

Wake word detection runs **entirely on your machine** with no cloud API. Only the transcription phase uses AssemblyAI. CPU usage while listening is approximately 2%.

## Getting Started

### Step 1: Train Your Wake Word

Record voice samples of your chosen wake word:

```bash
voclip --train-wakeword
```

This will guide you through recording 8 samples. For each sample:
1. Press Enter when ready
2. Say your wake word clearly (a beep confirms recording started)
3. Wait for the stop beep (3 seconds per sample)

The wake word file is saved to `~/.config/voclip/wakeword.rpw`.

**Tips for good training data:**
- Speak at your normal pace and volume
- Vary your tone slightly between samples (don't be robotic)
- Record in the same environment where you'll use it
- 8 samples is the default and works well; you can use more with `--wakeword-samples 12`

### Step 2: Test Detection

Verify your wake word is being recognized:

```bash
voclip --test-wakeword
```

Say your wake word repeatedly. Each detection prints the score and plays a beep:

```
Testing wake word detection (sensitivity: Medium, Ctrl+C to stop)...
Say your wake word. Detections will be printed.

  DETECTED: "hey voclip" (score: 0.672)
  DETECTED: "hey voclip" (score: 0.583)
```

Press `Ctrl+C` to stop. If detection is unreliable, see [Tuning Sensitivity](#tuning-sensitivity) below.

### Step 3: Run in Listen Mode

Start the always-on hands-free mode:

```bash
voclip --listen
```

The workflow repeats in a loop:
1. Listens for your wake word (local, no network)
2. On detection, plays a beep and connects to AssemblyAI
3. Transcribes your speech
4. Types the transcript at your cursor position
5. Plays a stop beep, returns to listening

> **Note:** Listen mode always types output (like `--type`). It does not use the clipboard.

Press `Ctrl+C` to exit listen mode.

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

To retrain your wake word, simply run `--train-wakeword` again. It overwrites the existing `wakeword.rpw` file.

```bash
# Retrain with more samples for better accuracy
voclip --train-wakeword --wakeword-samples 12
```

## Training Options

| Flag | Default | Description |
|------|---------|-------------|
| `--wakeword-samples <N>` | 8 | Number of voice samples to record |
| `--wakeword-name <PHRASE>` | "hey voclip" | Cosmetic label shown in detection logs (does not affect detection). Can be used standalone to save to config, or with `--train-wakeword` to set during training. |

## How It Works

Wake word detection uses a technique called **Dynamic Time Warping (DTW)** on **MFCC features** (Mel-Frequency Cepstral Coefficients):

1. During training, your voice samples are converted to MFCC feature vectors and averaged into a reference template
2. During detection, incoming audio is continuously converted to MFCCs and compared against the template using DTW
3. When the similarity score exceeds the threshold for enough consecutive frames, a detection fires

The entire model is under 100 KB and processes each 30ms audio frame in less than 1ms.

**Gain normalization** is enabled by default, which helps handle volume differences between your training environment and actual usage.
