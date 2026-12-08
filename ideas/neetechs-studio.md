# Neetechs Studio

**Status:** Idea / proposed architecture — not implemented
**Date:** 2026-12-07
**Product:** Neetechs Studio
**Domain:** studio.neetechs.com (proposed)
**Repository:** Neetechs_Studio (proposed)
**Tagline:** Your creativity. Your AI. Your keys.

## Vision

A free, privacy-focused browser-based creative workspace, with a lightweight video editor comparable in concept to CapCut, plus optional cloud AI video, image, music and audio tools. Ordinary editing must work without an AI provider account or installation. Users can bring their own provider credentials through Neetechs MyAccount. Build for personal creators first; expand into reusable creative workflows later.

## Requirements and constraints

- Angular browser editor; no installed desktop software.
- Local browser editing/export by default, using the user's CPU/GPU. AI generation runs remotely, never on the user's personal GPU.
- Optional remote export could be added later if users cannot render locally.
- No mandatory S3 storage, mandatory upload of editing projects or AI subscription.
- Integrate existing Django, PostgreSQL, MyAccount and n8n infrastructure.
- User-owned API credentials and provider quotas; no silent fallback to Neetechs-funded keys.
- Free cloud GPU/API access is best-effort, not an unlimited or production availability guarantee.
- Orange/purple Neetechs visual identity, no pink; accessible controls and responsive layout.

## Product modules

| Module | Scope |
|---|---|
| Video Studio | Timeline editing, transitions, text, audio, image-to-video and text-to-video |
| Image Studio | Image generation and editing; reusable character references |
| Music Studio | Optional external music generation; related existing AI music idea |
| Audio Studio | Voice, audio mixing, cleanup and conversion |
| Integration Gateway | Shared MyAccount provider connections, permission and usage management |

## Architecture

Angular Studio → Django API (auth, metadata, job ownership, permissions) → n8n orchestration → Django provider gateway → external cloud AI providers.
Ordinary media editing remains in Angular/browser workers. Generated media is fetched through authorized, expiring downloads and imported into the browser workspace.

| Technology | Responsibility |
|---|---|
| Angular + Signals | UI and reactive editor state |
| Angular CDK | Drag/drop and accessible interaction primitives |
| Canvas/WebGL | Frame composition, preview, effects and layers |
| WebCodecs | Decode/encode where supported; capability detection |
| Mediabunny | Media container reading/writing, streaming and export |
| Web Audio API | Audio playback, mixing, gain and waveforms |
| Web Workers | Decode/encode and expensive processing off the UI thread |
| IndexedDB + OPFS | Project metadata and local media; storage quota and recovery handling |
| Django + PostgreSQL | Authoritative account, credential, permission and cloud job records |
| n8n | Asynchronous remote generation orchestration |
| FFmpeg | Optional server conversion/rendering; FFmpeg.wasm only as a measured browser fallback |

Angular SSR routes should lazy-load the editor and initialize browser-only APIs after hydration. Keep frame buffers and media handles out of reactive state; use bounded caches, proxy previews if needed, and release resources when clips close.

### Editor interface

Left media library (upload, AI, images, audio, text), central preview/player, right clip properties, bottom multitrack timeline with ruler, playhead, waveform, trim/split, snap, zoom, undo/redo and export controls. Include project autosave, explicit local-storage warnings, project import/export, keyboard shortcuts and accessible interactions. Mobile layouts can prioritize basic editing.

### Project model

Versioned project manifest: canvas width/height, aspect ratio, frame rate, duration, media assets, tracks, clips (start, source in/out, duration, transforms, opacity, audio gain), effects, transitions and keyframes. Keep source media immutable; edits are non-destructive. Store media references in OPFS/IndexedDB, support portable project bundles and recovery when browser storage is cleared. Cloud metadata sync is optional and must not imply media backup.

### Export

Render composed frames and mix audio using a common timeline clock; encode with WebCodecs when available, mux with Mediabunny, and stream output where supported. Start with 720p/1080p MP4 H.264/AAC if the browser supports the chosen codecs; offer WebM fallback. Feature-test codecs, memory and storage. Provide export progress, cancellation and clear compatibility errors. Test audio/video synchronization, variable frame rate inputs, rotation metadata and long projects. No guarantee of identical codec support on all browsers.

## MyAccount: centralized BYOK integrations

Proposed route: myaccount.neetechs.com/integrations. Support add/verify/connect, masked credential display, replace, revoke, provider-specific scopes, model availability and explicit paid-operation permission. Reuse for other Neetechs modules (Apply, chat, coding, automation, image and music) where appropriate.

Proposed Django app: integrations. Entities: integration_providers, user_integrations, integration_permissions, integration_usage, integration_audit_logs, generation_jobs. Use ownership-scoped queries, provider credential version, validation status, expiration/revocation and non-secret metadata.

Security: encrypt credentials with authenticated encryption (e.g. AES-256-GCM with unique nonces and managed key rotation); master keys outside PostgreSQL. TLS; secrets never returned to Angular or stored in browser persistence, n8n logs, traces, job payloads or error messages. n8n receives opaque job IDs and scoped service authentication, not long-lived user keys. Django gateway decrypts only for authorized provider requests. Enforce cross-user isolation, module consent, revocation, idempotency, per-user rate limits, safe provider URL allowlists, file size/type validation, SSRF protection and sanitized logs. Never silently switch to paid usage or company keys. Paid actions require clear estimates/authorization where available.

## Cloud AI provider strategy

| Provider | Intended use | Caveats |
|---|---|---|
| Hugging Face Spaces / Gradio | First experimental image-to-video provider using available models | Verify each Space's API schema, terms, user-token quota attribution, commercial permission, queue and reliability; free ZeroGPU is limited |
| Kaggle | Experimental GPU notebook batch jobs | Verify API, GPU quotas, permitted automation/use; not a dependable interactive production service |
| Google Colab | Research/prototype only | Free notebook runtimes are not a reliable always-on backend; do not build production around them |
| Google AI / Veo | Optional official paid video API | Separate from consumer Flow free credits; verify billing and API support |
| Runway / Kling | Optional paid provider adapters | Verify actual API credential types, costs and usage rights |

Candidate model families: LTX Video, Wan 2.2, CogVideoX, HunyuanVideo; choose an actually accessible endpoint after a proof of concept. No assumption that a model's open weights grant unlimited hosted compute or commercial usage.

## n8n generation workflow

1. Receive authenticated job ID from Django; validate job state and ownership server-side.
2. Select requested provider/model and check permission, capabilities, quota and optional cost ceiling through gateway.
3. Stage image/input temporarily; use authorized provider upload, never a public permanent bucket.
4. Submit remote generation; record provider job ID and idempotency key.
5. Wait/poll or process verified webhook/streaming event (Gradio client adapter if needed).
6. Handle queue, rate limit, quota, cancellation, provider errors and retryable failures with bounded backoff; never blindly retry a possibly billed submission.
7. Retrieve video to temporary server storage or authorized provider URL; validate file.
8. Update Django job result and expose authenticated short-lived download.
9. Delete expired inputs/outputs; enforce disk quotas and cleanup after errors.

State model: queued, submitting, running, succeeded, failed, canceled, expired; include uncertain submission/reconciliation when provider outcome is ambiguous. Return an accepted job ID immediately; UI polls or subscribes to status. Do not block a web request on rendering.

## Music video use case

Upload song and optional lyrics → segment using actual audio timestamps → generate storyboard → create consistent character/reference images → animate chosen shots remotely → import into timeline → add camera zoom, rain/steam effects, cuts and transitions → synchronize with music → export.

Example: Leave the Light On, a four-minute satirical jazz song. A man speaks to an unseen imaginary friend in a vintage café; visual metaphors include an old key, empty fountain, occupied desk, upstairs/downstairs, offered bread, unopened envelope, windows and leaking roof. Keep symbolism subtle rather than explaining it to viewers. Plan roughly 10–15 scenes, 30–40 storyboard images, 30–48 short clips (5–8 seconds), with reusable shots and a 20–30 second proof of concept. Timing must follow actual audio. Free/basic version can animate still images in the editor and use only a few AI-generated motion clips.

## Roadmap and acceptance criteria

1. Browser editor MVP: import media, timeline, playback/seek, trim/split/delete, undo/redo, autosave and playable MP4 or supported WebM export; prove four-minute music + images/video editing with no cloud upload.
2. Advanced editing: multitrack composition, text/subtitles, transitions, crop, rotation, keyframes, filters, waveform and audio mixing; test export/preview parity and responsiveness.
3. MyAccount BYOK: shared provider registry, secure encryption, authorization, connection tests, revoke and audit; automated cross-user and secret-leak tests.
4. Hugging Face proof of concept: one permitted image-to-video endpoint, provider gateway and n8n job workflow; verify token quota attribution and actual output. Handle unavailable free quota honestly.
5. Studio AI panel: provider/model selectors, prompt, reference image, supported duration/aspect/resolution, progress, cancellation, preview and insert into timeline.
6. Expand optional adapters (Kaggle only if permitted, official paid APIs), image/music/audio integration and provider-specific cost controls.
7. AI-assisted storyboard, clip sequencing, music synchronization and subtitles; optional remote rendering only after cost/security assessment.

## Costs, risks and testing

Browser editing reduces server compute and storage but uses the user's hardware, battery and local disk. Existing server/n8n capacity is not inherently free at scale: bandwidth, temporary disk, database and orchestration can cost money. Free cloud inference has queues, quotas, terms and changing endpoints. Commercial rights vary by provider/model. No guaranteed unlimited free service.

Test Chromium/Firefox/Safari capability differences, low-memory devices, large files, corrupted media, codec fallback, audio sync, long exports, recovery from refresh, storage exhaustion, job cancellation, provider downtime, quota errors, permission revocation, duplicate requests and credential isolation. Review dependency licenses and provider terms before public launch.

## Proposed naming

Product: Neetechs Studio (not AI-only). Repository: Neetechs_Studio. Django app: studio. Browser engine: StudioEngine. API: /api/v1/studio/. n8n folder: Neetechs Studio. Shared MyAccount section: API Integrations.

This is a documentation-only idea. No repository scaffolding, provider credentials, live workflows, DNS changes, deployments or API calls are authorized by saving this concept.
