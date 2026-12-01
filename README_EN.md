# ffmpeg-skill — a local video editor in FFmpeg tools for an AI agent

> **Important:** this is a third-party skill. Review it yourself before installing, install it only from its official sources (the npm package or the GitHub repository), and do not run scripts without reading them first.

## What does this skill do?

It gives a coding agent a complete local video editor: **41 tools** built on `ffmpeg` and `ffprobe` — cutting, joining, silence removal, fitting to duration and aspect, captions and karaoke, overlays and motion graphics, HDR → SDR, audio clean-up, sync, loudness, delivery checks, and batch folder processing. The agent probes your file first from real numbers, then performs the edit, then verifies the result itself before saying "done". All of it offline, with no cloud and no API keys. The two skill files in this repository (`SKILL.ar.md` in Arabic and `SKILL.en.md` in English) explain the full workflow and the "request → command" table to the agent.

## Why it helps the Arab user

- **Make vertical Shorts, Reels and TikTok clips (1080×1920) straight from your footage**: 16:9 → 9:16 conversion, burned-in Arabic captions, loudness set to -14 LUFS, platform-ready export — in one agent request.
- **Saves hours of manual editing**: removing pauses and fillers, cutting the best 60 seconds from a long recording, cutting on the beat.
- **Handles phone footage** (variable frame rate clips, iPhone HDR that looks washed out) with written rules for it.
- **No upload, no subscription**: your files stay on your machine, and the tools use only the Python standard library.
- **Runs on Windows, macOS and Linux** whenever FFmpeg 6.1+ and Python 3.10+ are present.

## Installation (verified steps — package 4.38.0, checked 1 December 2026)

1. Install the requirements: FFmpeg 6.1 or newer, and Python 3.10 or newer.
2. The official agent install (npm package named `ffmpeg-skill`):
   ```sh
   npx ffmpeg-skill setup
   ```
   Or manually: place the skill folder in your agent's skills folder.
3. Put the matching skill file (`SKILL.ar.md` or `SKILL.en.md`) in your agent's skills folder, or paste its contents into a conversation with the agent.
4. Quick check that the tools work:
   ```sh
   python3 <skill-dir>/scripts/probe.py clip.mp4 --json
   ```

**A note on transcription:** transcribing captions (`caption.py --transcribe`) needs a local transcription engine (such as Whisper); without one the command refuses with install lines instead of guessing. Burning Arabic captions from a ready-made SRT file works with no engine — but it needs an Arabic font installed on your machine (such as Noto Sans Arabic).

## Test results (1 December 2026 — isolated environment: Ubuntu 24.04.5 x86_64, FFmpeg 8.1.2, Python 3.12.3)

The official npm package `ffmpeg-skill-4.38.0.tgz` was downloaded with `npm pack`, extracted into an isolated folder, and its tools were run directly from the published package on ffmpeg-generated test clips (colours + tones) and on an Arabic SRT file I wrote myself:

| Test | Result |
| --- | --- |
| `probe.py clip1.mp4 --json` | ✅ 1280×720, 25 fps, H.264, 2.0 s |
| `fit.py --aspect 9:16 --width 1080 --fit crop` | ✅ `vertical.mp4`: 1080×1920, 2.0 s |
| `caption.py vertical.mp4 --srt subs.srt` (Arabic captions) | ✅ `captioned.mp4`: 1080×1920; the white-pixel fraction in the frame rose from 0.0000 to 0.0016 — the Arabic caption glyphs were genuinely burned into the picture |
| `loudness.py -I -14 --tp -1` | ✅ -14.0 LUFS, true peak -9.9 dBTP |
| `check.py loud.mp4 --platform reels` | ✅ 13 checks, 0 failed, 1 advisory warning (suggests a toggleable subtitle track; burned-in captions are not a track — expected) |
| `silence.py gap.mp4` (a 6 s clip with 2 s of silence in the middle) | ✅ output 4.4 s, no cut warnings |

## Attribution and licence

- **Original author:** kajisho5 — original repository: https://github.com/kajisho5/ffmpeg-skill (about 13,080 stars on 1 December 2026; 306 releases; created 3 September 2026).
- **Licence:** MIT — the full text is in `LICENSE`.
- **The skill files here** are a community translation and rewording, not affiliated with or endorsed by the original author.

## Video: how to download the skill

An upcoming tutorial video (~60 seconds) explains the installation from zero to the first vertical, captioned, publish-ready short clip — **its link will be added here on publication**. The ready-made video brief is in `VIDEO_BRIEF.md`.

## Files in this repository

| File | Contents |
| --- | --- |
| `SKILL.ar.md` | The full skill in Arabic (workflow, request table, commands) |
| `SKILL.en.md` | The same skill in English, with the same instructions and commands |
| `README.md` | The Arabic version of this file |
| `README_EN.md` | This file (English) |
| `LICENSE` | The MIT licence text |
| `VIDEO_BRIEF.md` | Ready-made brief for the ~60-second intro video |
