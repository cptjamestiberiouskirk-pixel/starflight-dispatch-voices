<div align="center">
  <img src="docs/icon.svg" alt="Starflight Dispatch Voices emblem" width="96" height="96" />

  # Starflight Dispatch Voices

  **Voice recordings for *Starflight: Junior Crew* (working title *Starflight Dispatch*). The game fetches each clip when its line is spoken, so 194 MiB of audio never ships in the game download.**

  [![Audio: MP3 44.1kHz Mono](https://img.shields.io/badge/Audio-MP3_44.1kHz_Mono-06b6d4?style=flat-square)](#verification-and-audio-specs)
  [![Bitrate: 128 kbps](https://img.shields.io/badge/Bitrate-128_kbps-0284c7?style=flat-square)](#verification-and-audio-specs)
  [![Hash: FNV-1a 32-bit](https://img.shields.io/badge/Hash-FNV--1a_32--bit-f59e0b?style=flat-square)](#fnv-1a-specification-and-typescript-client)
  [![Clips: 1,524 MP3s](https://img.shields.io/badge/Clips-1%2C524_MP3s-10b981?style=flat-square)](#asset-breakdown)
  [![License: Source-Available Personal-Use](https://img.shields.io/badge/License-Source--Available_Personal--Use-64748b?style=flat-square)](LICENSE.md)

  [Why](#why) | [Features](#features) | [Architecture](#architecture) | [Asset breakdown](#asset-breakdown) | [FNV-1a client](#fnv-1a-specification-and-typescript-client) | [Playback rules](#playback-priority-state-machine) | [Verification](#verification-and-audio-specs) | [License](#attribution-and-license)
</div>

---

## Why

[*Starflight: Junior Crew*](https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public) is a fan remake of the 1986 space exploration game *Starflight*. Its alien ships answer from the original 556-line comm table, and its bridge crew trade 980 lines of banter. Recording those lines produced 1,524 MP3 files and 194.23 MiB of audio, far more than the rest of the game's download needs.

This repository holds the recordings on their own. The game's `voice.ts` fetches a clip from GitHub the first time its line is spoken, decodes it with the Web Audio API and keeps recent clips in memory. Players who are offline, or who turn recorded voices off, still read every line as text.

## Features

### 1. No manifest: file names come from the dialogue itself

<div align="center">
  <img src="docs/screen-1-zero-manifest-routing.png" alt="Grid of comm table IDs 1 to 556 colored by speaker with the four unrecorded IDs marked, the FNV-1a function, and five real banter lines with their hashes verified against crew/" width="880">
  <p><em>Alien and captain lines are found by their comm table ID. Crew banter is found by hashing the exact line text, so the game never downloads an index.</em></p>
</div>

- **Comm lines by ID:** `aliens/<id>.mp3` covers comm table IDs `1` to `556`, and 552 of them are recorded. IDs `185`, `186` and `187` are Mysterion transmissions written as binary digit groups, which the game plays as synthesized tones. ID `513` is the `[Communications Terminated]` interface cue.
- **Crew lines by content:** `crew/<hash>.mp3` is named by the 32-bit FNV-1a hash of the line's exact UTF-8 bytes, written as 8 lowercase hex digits. All 972 files match a line in the game's `banter.ts`. The other 8 entries in its banter list are dockworker nicknames for the ship, which stay text only.
- **Edits cannot desync:** Changing a banter line changes its hash, so an old recording can never play under new words. The new line stays silent until its own file is added.
- **Neutral names:** Lines that would name the player's captain or ship were recorded with a neutral word in place of the name, while the game shows the player's chosen name on screen.

### 2. Streaming, caching and who gets to speak

<div align="center">
  <img src="docs/screen-2-webaudio-and-priority.png" alt="The six steps voice.ts takes for a comm line, the three-deep comm queue, the banter gate, the two 40-entry LRU caches and the offline fallback" width="880">
  <p><em>Comm lines play in order without cutting each other off. Crew banter speaks only when the comm channel is quiet, and a failed fetch costs one warning before the line falls back to text.</em></p>
</div>

- **Fetch and decode:** `fetch(url, { mode: 'cors', credentials: 'omit' })`, then `decodeAudioData`. Decoded `AudioBuffer`s go into two separate 40-entry LRU caches, one keyed by comm ID and one by crew hash.
- **Comm queue:** While a comm line plays, up to 3 more wait in order. A fourth waiting line drops the oldest one. Ending the comm link or the encounter stops the clip and empties the queue.
- **Banter yields:** A comm line stops any crew clip that is playing. A banter line plays only when no comm line is playing or waiting, and only when crew banter is switched on in Settings; otherwise it stays text.
- **Per-species sound:** Each alien species has its own Web Audio filter preset. A garble ratio for weak links narrows the band and mixes in static, and above 50% only static remains.
- **Offline:** A failed fetch logs one `console.warn` and marks that ID or hash as failed for the session. It is not retried, and gameplay continues with subtitles.

## Architecture

<p align="center">
  <img src="docs/dispatch-pipeline.svg" alt="Starflight Dispatch voice loading pipeline: comm ID to aliens/ID.mp3 and banter text through FNV-1a to crew/HASH.mp3" width="100%" />
</p>

```mermaid
flowchart LR
  subgraph Game["Starflight: Junior Crew (voice.ts)"]
    A["Comm line: lineId 1..556, race, garble"]
    B["Banter line: exact text from banter.ts"]
    H["fnv1a32(text): 8 lowercase hex digits"]
    C1[("aliens LRU: 40 AudioBuffers")]
    C2[("crew LRU: 40 AudioBuffers")]
    P["Web Audio graph: species preset, band-pass, static, gain"]
  end
  subgraph Repo["This repository on raw.githubusercontent.com"]
    R1["aliens/ID.mp3 (552)"]
    R2["crew/HASH.mp3 (972)"]
  end
  A -->|"cache miss"| R1
  B --> H -->|"cache miss"| R2
  R1 -->|"fetch, decodeAudioData"| C1 --> P
  R2 -->|"fetch, decodeAudioData"| C2 --> P
```

The game builds both URLs from fixed base paths in `voice.ts`:

```text
https://raw.githubusercontent.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices/main/aliens/<lineId>.mp3
https://raw.githubusercontent.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices/main/crew/<fnv1a32>.mp3
```

Nothing in this repository is read at runtime except the requested MP3. Adding a recording means adding a file with the right name; there is no index to regenerate.

## Asset breakdown

| Directory | Files | Naming | Size | Contents |
| :--- | ---: | :--- | ---: | :--- |
| [`aliens/`](aliens/) | **552** | `aliens/<id>.mp3`, IDs `1` to `556` | **86.55 MiB** (`90,758,391 B`) | Alien comm table lines and the captain's side of each conversation |
| [`crew/`](crew/) | **972** | `crew/<hash>.mp3`, 8 hex digits | **107.67 MiB** (`112,904,529 B`) | Bridge crew banter, named by the FNV-1a hash of each line |
| **Total** | **1,524** | | **194.23 MiB** (`203,662,920 B`) | About 3.5 hours of speech at 128 kbps |

<details>
<summary><strong>Recorded comm lines by speaker</strong></summary>

Speaker groups and filter presets come from `src/commData.ts` and `voice.ts` in the game repository.

| Speaker | Comm race ID | Recorded lines | Web Audio preset |
| :--- | ---: | ---: | :--- |
| Elowan | 1 | 76 | `elowan` |
| Gazurtoid | 2 | 19 | `gazurtoid` |
| Mechans | 3 | 89 | `mechans` |
| Mysterions | 4 | 0 (3 lines played as tones) | none |
| Nomad | 5 | 8 | `nomad` |
| Spemin | 6 | 101 | `spemin` |
| Thrynn | 7 | 100 | `thrynn` |
| Veloxi | 8 | 105 | `veloxi` |
| Veloxi Drone | 10 | 2 | `nomad` |
| Minstrels | 11 | 9 | `minstrels` |
| Captain (player) | 16 | 37 (plus the unrecorded `513` cue) | none, plays dry |
| Derelict | 19 | 6 | `noah` |
| **Total** | | **552** | |

</details>

## FNV-1a specification and TypeScript client

Crew file names use standard 32-bit FNV-1a over the line's raw UTF-8 bytes:

| Parameter | Value |
| :--- | :--- |
| Offset basis | `0x811c9dc5` |
| Prime | `0x01000193` |
| Step | `hash ^= byte`, then `hash = Math.imul(hash, prime) >>> 0` |
| Input | Exact line text as written in `banter.ts`, encoded as UTF-8 |
| Output | Unsigned 32-bit value as 8 lowercase hex digits, zero-padded |

```ts
const CDN_BASE =
  'https://raw.githubusercontent.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices/main';

/** 32-bit FNV-1a over UTF-8 bytes, as 8 lowercase hex digits (same as voice.ts). */
export function fnv1a32(text: string): string {
  const bytes = new TextEncoder().encode(text);
  let hash = 0x811c9dc5;
  for (let i = 0; i < bytes.length; i++) {
    hash ^= bytes[i];
    hash = Math.imul(hash, 0x01000193) >>> 0;
  }
  return hash.toString(16).padStart(8, '0');
}

export const alienVoiceUrl = (lineId: number) => `${CDN_BASE}/aliens/${lineId}.mp3`;
export const crewVoiceUrl = (line: string) => `${CDN_BASE}/crew/${fnv1a32(line)}.mp3`;
```

These pairs are real lines from `banter.ts`, and each hash matches a file in [`crew/`](crew/):

| Line | Hash |
| :--- | :--- |
| `Pre-flight checklist item 417: ensure all emergency snack rations are secured.` | [`0e272e2b`](crew/0e272e2b.mp3) |
| `Operations charter loaded into memory. Statistical probability of mission success: 41.3%.` | [`4e4096bf`](crew/4e4096bf.mp3) |
| `Behold, crew! We shall descend upon this uncharted world like thunderous gods of exploration!` | [`b59ec1c5`](crew/b59ec1c5.mp3) |
| `If we follow Interstel Regulation 804 subsection C, nothing can possibly go wrong!` | [`b6d93657`](crew/b6d93657.mp3) |
| `Leaving orbit. Fuel cost of departure: 1.2 m³. Expected profit margin: satisfactory.` | [`5d43f630`](crew/5d43f630.mp3) |

The last line is 84 characters but 85 bytes, because `³` encodes as two UTF-8 bytes. Hashing UTF-16 code units instead of UTF-8 bytes gives a different name for any line like that. The game also looks up the trimmed text, so a stray leading or trailing space still finds its file.

## Playback priority state machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Comm: playVoiceLine(id)
    Idle --> Banter: playCrewVoice(hash), banter on, no comm waiting
    Banter --> Idle: clip ends
    Banter --> Comm: playVoiceLine(id) stops the crew clip
    Comm --> Comm: another comm line arrives, queue it (max 3, drop oldest)
    Comm --> Comm: line ends, play next in queue
    Comm --> Idle: line ends, queue empty
    Comm --> Idle: stopAlienPlayback() when the link or encounter ends
    note right of Comm
        Banter requests in this state stay text only.
        ID 513 and IDs failed this session are skipped.
        Race 4 and IDs 185 to 187 play as 900 Hz and 400 Hz tones.
    end note
```

Each comm line takes the same path. It stops any crew clip, joins the queue if another comm line is playing, and is skipped if it is `513` or already failed this session. Mysterion IDs play as tones. Anything else comes from the `aliens` cache or is fetched and decoded, then plays through its species preset. When a clip ends, its `onended` handler starts the next queued line.

The game logs each step to the console in a fixed format. This sample comes from the game's mock Web Audio tests:

```text
[voice] line 1 playing 1.0s garbled 0% fx elowan
[voice] line 513 queued (1 waiting)
[voice] line 2 queued (2 waiting)
[voice] line 2 playing 1.0s garbled 0% fx elowan
```

## Verification and audio specs

Every figure in this README was checked against the files on disk:

| Check | Result |
| :--- | :--- |
| `aliens/` file count and names | 552 files named `1.mp3` to `556.mp3`; the only missing IDs are `185`, `186`, `187` and `513` |
| `crew/` file names | 972 files, each named with 8 lowercase hex digits |
| Crew hashes against `banter.ts` | All 972 match the FNV-1a hash of a line from `getAllBanterLines()`; 8 of its 980 entries (dockworker ship nicknames) have no file |
| MP3 frame headers | The first audio frame of all 1,524 files, after an ID3v2 tag, is MPEG-1 Layer III, 128 kbps, 44.1 kHz, mono |
| Total size | 203,662,920 bytes (194.23 MiB) |
| Diagrams | `docs/dispatch-pipeline.svg` and `docs/icon.svg` parse as XML |

To recheck the counts and size from a clone (PowerShell 7):

```powershell
$a = Get-ChildItem aliens -File; $c = Get-ChildItem crew -File
"aliens: $($a.Count)  crew: $($c.Count)  bytes: $((($a + $c) | Measure-Object Length -Sum).Sum)"
1..556 | Where-Object { -not (Test-Path "aliens/$_.mp3") }   # prints 185 186 187 513
```

The two feature screens were rendered from the same checks: the render script reads the comm table, hashes the sample lines, checks every file name and frame header, and stops before drawing if any of them disagree.

## Attribution and license

- **Provenance:** The alien comm dialogue and setting come from the 1986 *Starflight* by Binary Systems, published by Electronic Arts. The bridge banter was written for *Starflight: Junior Crew*. All clips were generated offline with ElevenLabs text-to-speech, with a distinct voice for each alien species and bridge role. [ATTRIBUTION.md](ATTRIBUTION.md) has the full provenance table and rights-holder notes.
- **License:** This repository uses the **Source-Available Personal-Use License** in [LICENSE.md](LICENSE.md). You may download it, stream or load the recordings for personal, noncommercial play of *Starflight: Junior Crew*, and study them. Redistributing, republishing, selling, training voice or machine-learning models on, or commercially reusing these recordings requires the maintainer's written permission, and other rights holders' permission may also be needed. It is not an open-source license.
- **Not affiliated:** This is an independent fan project. Binary Systems, Electronic Arts and ElevenLabs have not endorsed or sponsored it.
- **Reports:** [CONTRIBUTING.md](CONTRIBUTING.md) covers audio bug reports and repository terms.

## Repository layout

| Path | Contents |
| :--- | :--- |
| `aliens/` | 552 comm line recordings, named by comm table ID |
| `crew/` | 972 banter recordings, named by FNV-1a hash |
| `docs/` | `icon.svg`, `dispatch-pipeline.svg` and the two feature screens above |
| `ATTRIBUTION.md` | Provenance and rights holders |
| `LICENSE.md` | Source-Available Personal-Use License |
| `CONTRIBUTING.md` | How to report audio problems |
