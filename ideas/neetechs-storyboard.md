# Neetechs Storyboard and Modular Creative Applications

**Status:** Deferred idea — not implemented
**Date:** 2026-12-22
**Related concept:** [Neetechs Studio](neetechs-studio.md)

## Vision

Separate creative services into specialized standalone applications so users know exactly where to go. Each app has a clear responsibility and can operate independently or exchange assets with others. Avoid a monolithic AI Studio interface.

## Application boundaries

| App | Responsibility |
|---|---|
| Music | Songs, lyrics, vocals and instrumentals |
| Script | Stories, screenplays and dialogue |
| Characters | Reusable characters, reference images and consistency |
| Images | Image generation, editing, backgrounds and keyframes |
| Storyboard | Convert scripts, lyrics and music into timecoded scenes and shots |
| Video | Text-to-video and image-to-video generation of short clips |
| Voice | Narration, dialogue, dubbing and voiceovers |
| Editor | Non-destructive multitrack timeline, trim, transitions, synchronization |
| Render | Shared encoding and composition engine; optional standalone UI |

## Workflow

Music/script + character references -> Storyboard -> Images/keyframes -> Video clips -> Editor timeline -> Render -> final MP4. Storyboard owns creative planning, not AI inference or final encoding. Keep provider adapters independent of the project format. A music video should use actual audio timing and allow scene-level regeneration without restarting the whole project.

## Shared infrastructure

Reuse Neetechs authentication, SDK, design system, project service, media asset contracts, AI gateway, storage, permissions and MCP tools. Use a versioned project manifest with stable project/scene/shot/asset IDs, integer timebase, source ranges, transitions, character references, prompts, generation settings and artifact checksums. Keep source assets immutable. User-owned provider credentials, explicit spending consent, and local-first media handling where practical.

## Free rendering strategy

- Browser: Angular, Canvas/WebGL, Web Workers, WebCodecs and Mediabunny for local composition, audio/video encoding and muxing. Detect codec support; MP4 H.264/AAC when available, WebM fallback. Stream output instead of holding full uncompressed video in memory.
- Native desktop: FFmpeg/FFprobe, hardware acceleration where supported, CPU fallback; normalize clips, apply cuts/transitions/effects, mix original song, verify duration and export. Use stream copy when compatible and no frame changes are needed.
- Economy mode: animate still images using pan/zoom/parallax, transitions and beat synchronization; no video inference required.
- Hybrid mode: mix locally animated stills with selected generated clips.
- Cinematic mode: AI video clips from optional local ComfyUI or authorized cloud provider adapters. Open-weight models still require compute, electricity and adequate hardware. No promise of unlimited free cloud inference.
- Keep rendering local by default. Remote rendering is optional and requires explicit cost and resource assessment.
- Review software/model licenses and codec distribution implications before release.

## Initial development order (proposed)

1. Shared media and project contracts.
2. Storyboard MVP: audio/script import, scene/shot planning, reference assets, editing and portable export.
3. Local rendering proof of concept using existing still images and original audio.
4. Characters and Images integrations.
5. Video provider adapters and Editor integration.
6. Optional Script, Voice and Music integrations.

## Acceptance criteria

Storyboard can run without AI-generated footage; users can import their own assets and export a project. A short local proof of concept must render without provider fees or cloud uploads. Verify video/audio sync, aspect ratio, frame rate, memory bounds, cancellation, failure recovery and playable output. AI assistants may manage scene plans and preview results through scoped MCP tools; paid operations require approval.

This is documentation only. Do not scaffold repositories, deploy applications, spend credits or begin implementation until the user returns to the idea.
