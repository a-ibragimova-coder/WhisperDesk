# 🎙️ WhisperDesk — Local Speech-to-Text

A real-time speech-to-text application that serves as a learning platform for understanding audio pipelines, latency tradeoffs, and transcription backends.
## Installation
### Prerequisites

- Python 3.8+
- A working microphone

### System Dependencies
- PortAudio is included in the PyAudio wheel; no additional installation needed.

### Python Dependencies

```bash
pip install pyaudio numpy
```

### Transcription Backends

**Option 1: faster-whisper (Recommended)**

Faster, higher-quality transcription:
```bash
pip install faster-whisper
```
Note: First run will download (~1 GB) the base model.

**Option 2: ollama (Fallback)**

Install ollama from https://ollama.ai/, then pull a model:
```bash
ollama pull qwen2.5:3b
```

## Usage

Run the script:
```bash
python day09_starter.py
```

The application will:
1. Detect your microphone
2. Initialize the transcription backend (faster-whisper or ollama)
3. Start listening and transcribing in real-time
4. Display each transcribed chunk with latency metrics
5. Accumulate a full transcript

To stop, press `Ctrl+C`.

## Configuration

Edit these constants in the script to tune behavior:

```python
RECORD_SECONDS = 2          # Chunk duration (2-8 seconds)
SILENCE_THRESHOLD = 650     # Audio RMS threshold for silence detection
```


## Output

For each audio chunk, WhisperDesk displays:
- **📝 Transcribed text**
- **⚡ Inference time**: Time to transcribe (backend performance)
- **Total latency**: Buffer + inference time (user experience)

At the end, you get a full transcript of the session.
## Troubleshooting

### No sound input detected
- Check that your microphone is properly connected
- Try unplugging/replugging USB microphones
- On Windows, check Sound Settings to ensure the right input device is selected

### ImportError for pyaudio
```bash
# macOS
brew install portaudio
pip install pyaudio

# Linux
sudo apt-get install portaudio19-dev
pip install pyaudio

# Windows (pip wheel should include PortAudio)
pip install --upgrade pyaudio
```

### Transcription backend fails
If neither faster-whisper nor ollama is working:
1. Install faster-whisper: `pip install faster-whisper`
2. Or install ollama: `ollama pull qwen2.5:3b`