# Contributing to Starflight Dispatch Voices

Thank you for your interest in **Starflight Dispatch Voices**, the on-demand dialogue audio repository for [*Starflight: Junior Crew*](https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public).

Because this repository serves deterministic, immutable audio paths to live game builds under a **Source-Available Personal-Use License**, contributions follow stricter rules than a standard open-source code project.

## What You Can Report or Contribute

1. **Audio Quality Bug Reports (Recommended):**
   Open an issue using the [Audio Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) template if you notice:
   - Clipping, pops, truncated endings, or silence in an `aliens/<id>.mp3` or `crew/<hash>.mp3` clip.
   - Mispronounced alien species terms, coordinates, or ship system names.
   - Wrong species or crew role voice assignment on a specific line.
   - A mismatch between a subtitle line in *Starflight: Junior Crew* and its expected 32-bit FNV-1a hash filename.
2. **Documentation Improvements:**
   Pull requests fixing typos, broken links, or technical clarifications in `README.md`, `ATTRIBUTION.md`, or `docs/*.svg` are welcome.

## Asset & Compatibility Guardrails

- **Do not rename or re-hash existing clips:** Live builds of *Starflight: Junior Crew* resolve `aliens/<id>.mp3` by integer comm ID and `crew/<hash>.mp3` by the exact UTF-8 32-bit FNV-1a hash (`0x811c9dc5` offset basis, `0x01000193` prime). Renaming files or altering hashed text breaks client lookup.
- **Do not submit unsolicited bulk voice regenerations:** Please open an issue before generating or replacing `.mp3` files. Voice casting, loudness balance, neutral-word substitution for player captain/ship names, and production provenance must remain consistent across the full 1,524-file catalog.
- **Audio specification:** Every recording in `aliens/` and `crew/` must be encoded as **MP3, mono, 44.1 kHz, 128 kbps CBR** with no embedded API keys or private metadata.
- **Intentionally unrecorded IDs:** Comm IDs `185`, `186`, `187` (synthesized Mysterion cues) and `513` (interface cue) are intentionally omitted from `aliens/`.

## Licensing & Noncommercial Terms

This project is governed by the [Source-Available Personal-Use License](LICENSE.md) and [ATTRIBUTION.md](ATTRIBUTION.md)—**not** an open-source license:

- Only submit material that you have the legal right to provide for personal, noncommercial fan-remake distribution.
- Never submit ripped commercial game audio, unlicensed third-party voice clones, or copyrighted music/sound effects from other franchises.
- By submitting a pull request, you agree that your contribution may be maintained and distributed as part of this repository under [LICENSE.md](LICENSE.md).
