<div align="center">
  <img src="docs/icon.svg" alt="Starflight Dispatch Voices Emblem" width="96" height="96" />

  # Starflight Dispatch Voices

  **On-demand alien comm and bridge crew voice recordings for *Starflight: Junior Crew* (*Starflight Dispatch*), streamed dynamically so the game client stays compact.**

  [![Audio: MP3 44.1kHz Mono](https://img.shields.io/badge/Audio-MP3_44.1kHz_Mono-06b6d4?style=flat-square)](#asset-summary)
  [![Bitrate: 128 kbps](https://img.shields.io/badge/Bitrate-128_kbps-0284c7?style=flat-square)](#asset-summary)
  [![Hash: FNV-1a 32-bit](https://img.shields.io/badge/Hash-FNV--1a_32--bit-f59e0b?style=flat-square)](#client-integration)
  [![Asset CDN: 1,524 Clips](https://img.shields.io/badge/Asset_CDN-1%2C524_Clips-10b981?style=flat-square)](#dispatch-architecture)
  [![License: Source-Available Personal-Use](https://img.shields.io/badge/License-Source--Available_Personal--Use-64748b?style=flat-square)](LICENSE.md)

  [Asset Summary](#asset-summary) · [Dispatch Architecture](#dispatch-architecture) · [Client Integration](#client-integration) · [Playback Behavior](#playback-behavior) · [Attribution and License](#attribution-and-license)
</div>

---

Voice pack repository serving voiced alien communications, captain responses, and bridge crew banter for [**Starflight: Junior Crew**](https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public) (originally developed as *Starflight Dispatch*), an independent fan remake inspired by the 1986 space exploration RPG *Starflight*. Instead of bundling ~194 MiB of audio into the downloadable game archive, the Web Audio client resolves and decodes individual lines from this repository as they are spoken.

## Asset Summary

| Directory | Files | Naming Scheme | Audio Format | Size | Contents |
| :--- | ---: | :--- | :--- | ---: | :--- |
| [`aliens/`](aliens/) | **552** | `aliens/<id>.mp3` (`1`–`556`*) | MP3, mono, 44.1 kHz, 128 kbps | **86.55 MiB** (`90,758,391 B`) | Original alien comm table lines and the captain's side of the talk, with a distinct voice per alien race. |
| [`crew/`](crew/) | **972** | `crew/<hash>.mp3` (`8` hex digits) | MP3, mono, 44.1 kHz, 128 kbps | **107.67 MiB** (`112,904,529 B`) | Bridge crew banter indexed by the 32-bit FNV-1a hash of the exact UTF-8 line text. |
| **Total** | **1,524** | Deterministic zero-manifest paths | MP3, mono, 44.1 kHz, 128 kbps | **194.23 MiB** (`203,662,920 B`) | Complete speakable comm and crew dialogue inventory. |

*\*Across comm table IDs `1`–`556`, four entries are intentionally unrecorded (`185`, `186`, and `187` are synthesized Mysterion transmissions, and `513` is a non-voiced interface cue), leaving all 552 speakable comm lines voiced.*

## Dispatch Architecture

<p align="center">
  <img src="docs/dispatch-pipeline.svg" alt="Starflight Dispatch Voice Resolution Pipeline" width="100%" />
</p>

No external JSON manifest is required at runtime. Every voice recording is addressed deterministically either by its integer comm table ID (`aliens/<id>.mp3`) or by the 32-bit FNV-1a hash of its UTF-8 subtitle string (`crew/<hash>.mp3`):

```mermaid
flowchart LR
  subgraph Input["Dialogue Trigger"]
    A["Alien / Captain Comm ID (1..556)"]
    B["Crew Banter Text (UTF-8 Bytes)"]
  end

  subgraph Lookup["Zero-Manifest URL Resolution"]
    C["Direct ID Path: aliens/<id>.mp3"]
    D["FNV-1a 32-bit Hash (8-char hex)"]
    E["Content Path: crew/<hash>.mp3"]
  end

  subgraph Engine["Web Audio Playback"]
    F["HTTPS Fetch (CORS, credentials: omit)"]
    G["decodeAudioData + 40/40 LRU Cache"]
  end

  A --> C --> F
  B --> D --> E --> F
  F --> G
```

> [!NOTE]
> **Neutral-Name Substitution:** Lines that name the player's captain or ship are recorded with a neutral word in place of the name, since the game shows the custom name the player chose on screen while streaming a single shared voice recording.

## Client Integration

Crew banter filenames use standard **32-bit FNV-1a** hashing over raw **UTF-8 bytes** (`0x811c9dc5` offset basis, `0x01000193` prime, unsigned 32-bit multiplication, zero-padded to 8 lowercase hexadecimal digits):

```ts
const CDN_BASE =
  'https://raw.githubusercontent.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices/main';

/**
 * Computes the 8-character lowercase hex FNV-1a 32-bit hash over UTF-8 bytes.
 */
export function fnv1aHex(text: string): string {
  const bytes = new TextEncoder().encode(text);
  let hash = 0x811c9dc5;
  for (let i = 0; i < bytes.length; i++) {
    hash ^= bytes[i];
    hash = Math.imul(hash, 0x01000193) >>> 0;
  }
  return hash.toString(16).padStart(8, '0');
}

export function resolveAlienVoiceUrl(lineId: number): string {
  return `${CDN_BASE}/aliens/${lineId}.mp3`;
}

export function resolveCrewVoiceUrl(banterText: string): string {
  return `${CDN_BASE}/crew/${fnv1aHex(banterText)}.mp3`;
}

// Verified examples matching live files in crew/:
// resolveAlienVoiceUrl(1)
//   -> ".../aliens/1.mp3"
// resolveCrewVoiceUrl("Pre-flight checklist item 417: ensure all emergency snack rations are secured.")
//   -> ".../crew/0e272e2b.mp3"
// resolveCrewVoiceUrl("Operations charter loaded into memory. Statistical probability of mission success: 41.3%.")
//   -> ".../crew/4e4096bf.mp3"
// resolveCrewVoiceUrl("Behold, crew! We shall descend upon this uncharted world like thunderous gods of exploration!")
//   -> ".../crew/b59ec1c5.mp3"
```

## Playback Behavior

In [*Starflight: Junior Crew*](https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public) (`voice.ts`), audio dispatch follows strict priority and caching rules to keep encounters responsive:

- **CORS Streaming & Decoding:** Clips are fetched with `mode: 'cors'` and `credentials: 'omit'` and decoded via Web Audio API `decodeAudioData`.
- **Bounded Memory Footprint:** Separate in-memory LRU caches retain the 40 most recently decoded `AudioBuffer` instances for `aliens/` and 40 for `crew/`.
- **Sequential Comm Queue:** Alien and captain comm lines play sequentially in encounter order without cutting one another short (up to 3 waiting comm clips; ending an encounter or closing the link clears playback immediately).
- **Non-Blocking Crew Banter:** Bridge banter never queues—a banter clip plays only when no comm transmission is active or waiting, otherwise remaining subtitle-only.
- **Silent Graceful Fallback:** Any unrecorded cue or network failure logs a single session warning and stays silent without retrying or interrupting gameplay.

## Attribution and License

- **Provenance & Inspiration:** Original alien communication dialogue and setting elements originate from the 1986 game *Starflight* (developed by Binary Systems and published by Electronic Arts). Voice synthesis and cast recordings were produced offline via ElevenLabs for personal, noncommercial fan-remake play. Full provenance details are documented in [ATTRIBUTION.md](ATTRIBUTION.md).
- **Personal-Use License:** This repository is provided under the **Source-Available Personal-Use License** in [LICENSE.md](LICENSE.md)—**not** an open-source or permissive redistribution license. Personal, noncommercial play and study are permitted within the scope of [LICENSE.md](LICENSE.md); redistributing, repackaging, training on, or commercially reusing these recordings requires prior written permission and any applicable third-party rights holders' consent.
- **Issue Reporting & Contributions:** See [CONTRIBUTING.md](CONTRIBUTING.md) for audio bug reporting guidelines and repository terms.
