# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project purpose

Docker environment serving OpenAI Whisper transcription via HTTP API, using the local NVIDIA GPU
(GTX 1060 6GB). Consumed externally by other applications (e.g. Obsidian plugins) over the network —
no local CLI usage is expected.

## Architecture

Single-service setup built on the public image `fedirz/faster-whisper-server:latest-cuda`
(no custom Dockerfile/app code — the image already implements an OpenAI-compatible ASR REST API,
i.e. `/v1/audio/transcriptions`, so any client built against the OpenAI Whisper API works by just
pointing its base URL here). See `docker-compose.yml`.

Chosen over `onerahmet/openai-whisper-asr-webservice` (the initial pick) because it's purpose-built
around faster-whisper/CTranslate2, exposes an OpenAI-compatible API natively (better fit for external
clients like Obsidian plugins), and supports loading models dynamically without a container restart.

- **GPU access**: wired via `deploy.resources.reservations.devices` (nvidia driver) — requires the
  NVIDIA Container Toolkit installed on the host.
- **Model selection**: controlled by the `WHISPER__MODEL` env var inside the container, sourced from
  `WHISPER_MODEL` in `.env`. Models are HuggingFace CTranslate2 repo ids, e.g.
  `Systran/faster-whisper-small`, `Systran/faster-whisper-medium`, `Systran/faster-whisper-large-v3`.
  `large-v3` may be tight on 6GB VRAM depending on compute type — validate before relying on it.
- **Compute type**: `WHISPER__COMPUTE_TYPE` (default `float16`) — precision/VRAM tradeoff; `int8` uses
  less VRAM at some accuracy cost.
- **Persistence**: downloaded model weights are cached in the `whisper-models` volume (mounted at
  the HuggingFace cache path) so switching/restarting doesn't re-download the model each time.
- **Port**: exposed on `WHISPER_PORT` (default `8001`, since `8000` is already used by another local
  service — `portainer`), host-side, mapped to the container's `8000`.

## Configuration

- `.env` (gitignored, real values) — copy from `.env.example` (tracked template) and adjust
  `WHISPER_PORT`, `WHISPER_MODEL`, `WHISPER_COMPUTE_TYPE`. `.env` also currently holds unrelated git
  identity/token values from repo setup — not part of the Whisper service config.

## Common commands

```
docker compose up -d          # start the ASR API
docker compose logs -f whisper # follow logs (watch for model download/load progress)
docker compose down           # stop
```

No build/lint/test tooling exists in this repo — it's a compose-only wrapper around a public image.
