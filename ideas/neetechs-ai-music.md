# Neetechs AI Music

**Date captured:** 2026-12-06  
**Status:** Future product idea — not implemented  
**Working name:** Neetechs Music

## Concept

A web platform that generates original songs and instrumental tracks from natural-language prompts, optionally with user-provided or AI-generated lyrics. Support multiple languages, including Arabic, English and Swedish, and allow users to choose genre, mood, instrumentation, vocal style and duration.

## Proposed architecture

- Angular frontend: prompt editor, lyrics editor, generation controls, audio player, history and downloads.
- Django API and PostgreSQL: authentication, project metadata, job state, usage limits and accounting.
- Local LLM: optional lyric writing, translation and prompt refinement.
- External music-generation APIs: offload GPU-intensive audio synthesis rather than requiring a GPU upgrade.
- Celery and Redis: asynchronous generation jobs, bounded retries, timeouts and idempotency.
- Object storage: generated audio with controlled access and retention.
- FFmpeg: audio conversion and metadata as needed.
- Optional n8n integration for permitted automation.

Implement a provider-independent adapter for submit, status, result retrieval and cancellation where supported. Keep API keys server-side, validate callbacks, and avoid duplicate paid requests after ambiguous failures.

## Candidate models

| Model/provider | Potential role |
| --- | --- |
| ACE-Step via fal.ai | Low-cost initial song-generation experiments |
| MiniMax Music | Alternative full-song and vocal generation |
| ElevenLabs Music | Premium candidate |
| Stable Audio | Instrumental generation |
| MusicGen | Local experimental baseline; released weights restrict commercial use |

Model availability, API schemas, current rates, language quality and output rights require verification before selection. No provider is committed.

## Preliminary cost model

An illustrative ACE-Step rate discussed was USD 0.0002 per generated second. At that rate, a three-minute track costs USD 0.036; 100 four-minute tracks cost USD 4.80. These are planning assumptions, not a guaranteed current quote, and exclude storage, bandwidth, failed or repeated generation, taxes and other infrastructure. Begin with a proposed USD 5 experiment budget; enforce spending limits before enabling public access.

## MVP and validation

1. Compare hosted providers using a small set of identical prompts and original lyrics, including Arabic pronunciation and dialect quality.
2. Measure cost per successful track, latency, audio quality, lyrics adherence, and failure rate.
3. Prototype one external provider using the existing application infrastructure and server-side credentials.
4. Add a simple generation form, job status, playback, downloads and generation history.
5. Add quotas, per-user cost tracking and provider fallback only when it will not trigger duplicate paid generation.
6. Review provider commercial terms, training/output rights, consent for voice references, data retention and distribution before a commercial launch.

## Longer-term options

- Multiple music providers and optional local inference workers.
- User credits and premium generation tiers.
- Song extension, remixing and editing where supported.
- Music for videos, podcasts, games and other creator workflows.

## References for future evaluation

- https://fal.ai/models/fal-ai/ace-step
- https://fal.ai/models/minimax/music-3
- https://elevenlabs.io/eleven-music-api
- https://platform.stability.ai/
- https://github.com/facebookresearch/audiocraft

This is a concept record, not an implementation decision. No production deployment, model purchase or API spending is authorized by this document.
