---
name: hermes-mac-audio-proxy
description: "Set up a Mac-based OpenAI-compatible STT (whisper.cpp) and TTS (macOS say) proxy for hermes-vox or hermes-audio-api, offloading slow on-device audio to a faster Mac."
x-omp-provenance:
  generator: manage_skill
  created: 2026-11-30T23:35:23.588Z
  updated: 2026-11-30T23:35:23.588Z
  sessions:
    - 01a22eb7-2363-7441-b62c-bbc99147a3c9
  projects:
    - /Users/ahmed/work
---

# Mac audio proxy for hermes-vox / hermes-audio-api

## Prerequisites
- macOS with Homebrew: `whisper-cpp`, `ffmpeg`.
- Whisper model at `~/models/whisper/ggml-base.en.bin` (download from ggerganov/whisper.cpp).

## Files
- `~/bin/hermes-stt-proxy.py` — stdlib HTTP server on 0.0.0.0:8088 exposing:
  - `GET /v1/models`
  - `POST /v1/audio/transcriptions` (forwards multipart to whisper-server /inference)
  - `POST /v1/audio/speech` (macOS `say` Samantha → ffmpeg → requested format)
- `~/bin/start-hermes-stt.sh` — starts whisper-server (127.0.0.1:8099) then proxy.

## Start
```bash
~/bin/start-hermes-stt.sh
```
Mac IP example: `192.168.50.45`; proxy URL `http://<mac-ip>:8088`.

## hermes-vox app
Settings → STT backend `remote`; URL `http://<mac-ip>:8088`; model `whisper`; key blank; test connection.

## hermes gateway (optional)
Install plugin: `hermes plugins install axAilotl/hermes-audio-api --enable`; set `AUDIO_API_KEY`. Configure hermes STT/TTS providers as `openai` with base URL `http://<mac-ip>:8088` to use Mac models. Gateway audio endpoint: `http://<gateway-ip>:8643`.

## Notes
- Port 8080 often occupied by signal-cli; use 8088.
- whisper-server uses Metal; model load takes ~15s.
- App has no remote TTS path; on-device Piper remains fastest for app TTS.
