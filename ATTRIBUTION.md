# Attribution and Asset Provenance

**Project direction and maintenance:** `cptjamestiberiouskirk-pixel`

This repository hosts the on-demand voice pack streamed by [**Starflight: Junior Crew**](https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public) (originally developed under the working title *Starflight Dispatch*), an independent, noncommercial fan remake inspired by the 1986 space exploration RPG *Starflight*.

This document records the provenance of the text and audio files stored here. Permissions granted to recipients are governed by the [Source-Available Personal-Use License](LICENSE.md).

## Provenance Summary

| Material | Path / Scope | Recorded Provenance |
| :--- | :--- | :--- |
| Original alien communication dialogue | `aliens/1.mp3` – `aliens/556.mp3` (552 files) | Spoken words correspond to the alien communication table (and player captain responses) from the 1986 *Starflight* by Binary Systems / Electronic Arts, traced through the maintainer's *Starflight* remake work. Four non-spoken entries (`185`, `186`, `187` synthesized Mysterion cues and `513` interface cue) are intentionally unrecorded. |
| Bridge crew banter dialogue | `crew/<hash>.mp3` (972 files) | Authored bridge banter lines written for *Starflight: Junior Crew*, content-addressed by the 32-bit FNV-1a hex hash of each exact UTF-8 subtitle line. |
| Voice synthesis and casting | `aliens/*.mp3`, `crew/*.mp3` | Pre-rendered offline using ElevenLabs text-to-speech (`MP3, mono, 44.1 kHz, 128 kbps`), giving each alien species and bridge role a distinct voice. Lines referencing custom player captain or ship names substitute a neutral spoken word while the client renders the player's chosen name on screen. |
| Visual documentation diagrams | `docs/icon.svg`, `docs/dispatch-pipeline.svg` | Maintainer-authored SVG vector artwork created for repository documentation. |

## Rights Holders and Disclaimers

- **1986 *Starflight* Heritage:** *Starflight* (1986) was created by **Binary Systems** and originally published by **Electronic Arts**. All original *Starflight* titles, trademarks, characters, alien species names, and original dialogue text remain the property of their respective rights holders.
- **Independent Noncommercial Fan Project:** *Starflight Dispatch Voices* and *Starflight: Junior Crew* are independent fan works created for personal, noncommercial play and study. They are **not** affiliated with, endorsed by, or sponsored by Binary Systems, Electronic Arts, or any other franchise rights holder.
- **Production Tools:** Mention of ElevenLabs identifies the voice generation tool used during offline production; it does not imply endorsement by ElevenLabs or grant any standalone license to voice models, synthetic voices, or third-party services.
- **No Permissive Redistribution:** Because these recordings incorporate fan-remake performances of original *Starflight* comm lines alongside project-owned dialogue and synthetic voice outputs, they are **not** released under MIT, CC0, Unlicense, or any open-source redistribution license. Refer to [LICENSE.md](LICENSE.md) for exact personal-use terms.
