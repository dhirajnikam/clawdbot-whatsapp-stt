# Clawdbot WhatsApp Voice Note Transcription (Offline)

This repo documents and packages a minimal **offline** speech-to-text (STT) setup for **Clawdbot** WhatsApp voice notes using **whisper.cpp**.

## What you get
- Incoming WhatsApp `.ogg` voice notes are transcribed to text automatically.
- No cloud APIs / no keys.
- Lightweight model option (**tiny**, ~75MB).

## Requirements
- Linux server (tested on Ubuntu 22.04)
- `ffmpeg`
- `whisper-cli` from **whisper.cpp**

## Install whisper.cpp
```bash
sudo apt-get update -y
sudo apt-get install -y git build-essential cmake ffmpeg

cd /tmp
git clone --depth 1 https://github.com/ggerganov/whisper.cpp.git
cd whisper.cpp
make build
sudo install -m 0755 ./build/bin/whisper-cli /usr/local/bin/whisper-cli
```

### Download a small model
```bash
cd /tmp/whisper.cpp
bash ./models/download-ggml-model.sh tiny
sudo mkdir -p /opt/whisper-cpp
sudo cp ./models/ggml-tiny.bin /opt/whisper-cpp/ggml-tiny.bin
```

## Install the wrapper script
```bash
sudo install -m 0755 ./whisper-transcribe /usr/local/bin/whisper-transcribe
```

Optional: point to a different model:
```bash
export WHISPER_CPP_MODEL=/opt/whisper-cpp/ggml-base.bin
```

## Enable in Clawdbot config
Add this to your `clawdbot.json`:

```json5
{
  "tools": {
    "media": {
      "audio": {
        "enabled": true,
        "maxBytes": 15728640,
        "timeoutSeconds": 60,
        "models": [
          {
            "type": "cli",
            "command": "whisper-transcribe",
            "args": ["{{MediaPath}}"],
            "timeoutSeconds": 60
          }
        ]
      }
    }
  }
}
```

Then restart the gateway.

## Test
```bash
whisper-transcribe /path/to/voice-note.ogg
```

## Notes
- For better accuracy (Hindi/Hinglish), consider `base` or `small` models.
- If you see timeouts, raise `timeoutSeconds` or use a smaller model.
