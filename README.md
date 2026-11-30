<div align="center">
  <img src="docs/icon.svg" alt="Starflight Dispatch Voices Emblem" width="96" height="96" />

  # Starflight Dispatch Voices

  **Voice recordings for *Starflight: Junior Crew* (*Starflight Dispatch*), loaded on demand when lines are spoken so the game download stays small.**

  [![Audio: MP3 44.1kHz Mono](https://img.shields.io/badge/Audio-MP3_44.1kHz_Mono-06b6d4?style=flat-square)](#asset-summary)
  [![Bitrate: 128 kbps](https://img.shields.io/badge/Bitrate-128_kbps-0284c7?style=flat-square)](#asset-summary)
  [![Hash: FNV-1a 32-bit](https://img.shields.io/badge/Hash-FNV--1a_32--bit-f59e0b?style=flat-square)](#how-the-game-finds-recordings)
  [![Clips: 1,524 MP3s](https://img.shields.io/badge/Clips-1%2C524_MP3s-10b981?style=flat-square)](#asset-summary)
  [![License: Source-Available Personal-Use](https://img.shields.io/badge/License-Source--Available_Personal--Use-64748b?style=flat-square)](LICENSE.md)

  [Asset Summary](#asset-summary) · [How the Game Finds Recordings](#how-the-game-finds-recordings) · [Client Integration](#client-integration) · [Playback Rules](#playback-rules) · [Attribution and License](#attribution-and-license)
</div>

---

This repository holds voice recordings for [**Starflight: Junior Crew**](https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public) (originally developed as *Starflight Dispatch*), a fan remake inspired by the 1986 space exploration game *Starflight*. Rather than packaging ~194 MB of audio into the game distribution, the game streams and decodes each line from GitHub as it is spoken.

## Asset Summary

| Directory | Files | Naming Scheme | Audio Format | Size | Contents |
| :--- | ---: | :--- | :--- | ---: | :--- |
| [`aliens/`](aliens/) | **552** | `aliens/<id>.mp3` (`1` to `556`*) | MP3, mono, 44.1 kHz, 128 kbps | **86.55 MiB** (`90,758,391 B`) | Original alien comm table lines and the captain's side of the talk, with a distinct voice per alien race. |
| [`crew/`](crew/) | **972** | `crew/<hash>.mp3` (`8` hex digits) | MP3, mono, 44.1 kHz, 128 kbps | **107.67 MiB** (`112,904,529 B`) | Bridge crew banter indexed by the 32-bit FNV-1a hash of the exact UTF-8 line text. |
| **Total** | **1,524** | Direct ID and text-hash paths | MP3, mono, 44.1 kHz, 128 kbps | **194.23 MiB** (`203,662,920 B`) | All spoken alien comm and crew banter lines. |

*\*Across comm table IDs `1` to `556`, four entries are intentionally unrecorded (`185`, `186`, and `187` are synthesized Mysterion transmissions, and `513` is a non-voiced interface cue), leaving all 552 speakable comm lines voiced.*

## How the Game Finds Recordings

<p align="center">
  <img src="docs/dispatch-pipeline.svg" alt="Starflight Dispatch Voice Loading Pipeline" width="100%" />
</p>

The game needs no manifest file at runtime. It finds recordings directly by number or text: alien and captain lines use their comm table ID (`aliens/<id>.mp3`), and crew banter uses the 32-bit FNV-1a hash of the line's exact text (`crew/<hash>.mp3`):

```mermaid
flowchart LR
  subgraph Input["Dialogue Trigger"]
    A["Alien / Captain Comm ID (1..556)"]
    B["Crew Banter Text (UTF-8 Bytes)"]
  end

  subgraph Lookup["File Path Lookup"]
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

## Playback Rules

[*Starflight: Junior Crew*](https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public) (`voice.ts`) plays clips with these rules:

- **CORS streaming and decoding:** Clips are fetched with `mode: 'cors'` and `credentials: 'omit'` and decoded via Web Audio API `decodeAudioData`.
- **In-memory cache:** Separate LRU caches retain the 40 most recently decoded `AudioBuffer` instances for `aliens/` and 40 for `crew/`.
- **Comm queue:** Alien and captain comm lines play in encounter order without cutting one another short (up to 3 waiting comm clips; ending an encounter or closing the link clears playback immediately).
- **Non-blocking crew banter:** Bridge banter never queues: a banter line plays only when no transmission is active or waiting, otherwise appearing as text only.
- **Silent fallback when offline:** Any unrecorded cue or network failure logs one warning per session and stays silent without retrying or interrupting gameplay.

## Attribution and License

- **Provenance & Inspiration:** Original alien communication dialogue and setting elements originate from the 1986 game *Starflight* (developed by Binary Systems and published by Electronic Arts). Voice synthesis and cast recordings were produced offline via ElevenLabs for personal, noncommercial fan-remake play. Full provenance details are documented in [ATTRIBUTION.md](ATTRIBUTION.md).
- **Personal-Use License:** This repository is provided under the **Source-Available Personal-Use License** in [LICENSE.md](LICENSE.md), not an open-source or permissive redistribution license. Personal, noncommercial play and study are permitted within the scope of [LICENSE.md](LICENSE.md); redistributing, repackaging, training on, or commercially reusing these recordings requires prior written permission and any applicable third-party rights holders' consent.
- **Issue Reporting & Contributions:** See [CONTRIBUTING.md](CONTRIBUTING.md) for audio bug reporting guidelines and repository terms.
