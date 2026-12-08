<div align="center">

# 🎵 AudioClear Aria

**Automatic 63-Instrument Audio-to-MIDI, Sheet Music (MusicXML 4.0 & TAB), and Chord Recognition AI**

[📄 Technical Report](https://www.audioclear.app/aria) ·
[🎹 Audio to MIDI](https://www.audioclear.app/features/audio-to-midi) ·
[🎼 Sheet Music](https://www.audioclear.app/features/audio-to-sheet-music) ·
[🎸 Chord Finder](https://www.audioclear.app/features/chord-finder) ·
[⚡ Enterprise API](https://www.audioclear.app/developers) ·
[🤖 Agent Skill](https://github.com/AudioClear/skills) ·
[🌐 llms.txt](https://www.audioclear.app/llms.txt)

<br />

<a href="https://www.audioclear.app/aria">
  <img src="assets/aria-cover.webp" alt="AudioClear Aria 63-instrument audio-to-MIDI and sheet music benchmark report" width="100%" />
</a>

</div>

---

## ✨ Overview

**AudioClear Aria** converts any audio or video recording into editable multi-track MIDI, sheet music, and beat-locked chords in a single automatic pass — no genre presets or manual solo/full-band switching required.

- 🎻 **63 Instruments Across 9 Families** — Pure automatic detection, or manual selection of up to **16 instruments** simultaneously ([full catalog](docs/instruments.md)).
- 🎯 **Expressive Dynamics & Zero Hallucinations** — Preserves real MIDI velocity and piano sustain pedal (`CC64`) with **0 phantom notes** across 66 evaluated recordings.
- 🎸 **62 Stereo Chord Qualities** — Major/minor triads, sevenths, extensions, altered voicings, and slash chords with 6-string guitar diagrams.
- ⚡ **Fast, DAW-Ready Exports** — Finishes a 3–4 minute song in **10–19 seconds** and exports **Performance MIDI**, **Quantized MIDI**, **per-instrument MIDI (`.zip`)**, **MusicXML 4.0**, **printable PDF**, and **Guitar/Bass TAB**.

---

## 📊 Benchmarks

Evaluated in pure automatic mode on **54 unquantized recordings across 9 public datasets** using unified `mir_eval` scoring ([raw JSON](benchmarks/results.json) · [model card](MODEL_CARD.md) · [full interactive report](https://www.audioclear.app/aria)).

### 🏆 Overall Accuracy (9 Public Datasets)

<p align="center">
  <img src="assets/chart-overall-accuracy.svg" alt="Overall audio-to-MIDI accuracy across 9 public datasets (54 unquantized tracks)" width="100%" />
</p>

<details>
<summary>📋 View per-dataset breakdown (9 datasets, 54 tracks)</summary>

<br />

| Dataset | Aria (Auto) | Songscription (Auto) | Songscription (Hybrid)* | Dettato 2.0 | MuScriptor-L |
|---|---:|---:|---:|---:|---:|
| ASAP Solo Piano (5) | **90.5** | 69.0 | 90.2* | 79.9 | 61.8 |
| RWC 2.0 Full-Band Pop (5) | **66.3** | 55.1 | 55.1 | 55.9 | 50.1 |
| Slakh2100 Studio (4) | **67.0** | 63.3 | 63.3 | 61.9 | 51.3 |
| MusicNet Chamber (5) | 62.9 | 59.5 | 59.5 | **63.4** | 55.2 |
| GuitarSet Acoustic (10) | **80.9** | 76.3 | 76.3 | 80.8 | 68.5 |
| Bach10 Quartets (10) | **92.6** | 78.5 | 78.5 | 92.4 | 63.8 |
| URMP Wind Trio (1) | **87.7** | 80.3 | 80.3 | **87.7** | 67.0 |
| GTSinger A Cappella (6) | 35.6 | **35.9** | **35.9** | 26.6 | 35.1 |
| Groove MIDI Solo Drums (8, MT3 F1) | **58.8** | 54.7 | 54.7 | 47.1 | 45.7 |
| **9-dataset overall macro (54)** | **71.4** | 63.6 | 66.0 | 66.2 | 55.4 |

*\*Songscription (Hybrid) uses manual Piano mode on ASAP and auto mode elsewhere.*

</details>

### 🎷 8/8 Instrument Family Sweep & Musical Fidelity

<p align="center">
  <img src="assets/chart-instrument-families.svg" alt="Accuracy by instrument family (8/8 sweep) across 54 unquantized tracks in automatic mode" width="100%" />
</p>

### 🎹 Solo Piano in Automatic Mode

<p align="center">
  <img src="assets/chart-solo-piano.svg" alt="Solo piano in automatic mode on ASAP classical recordings" width="100%" />
</p>

### 🎼 Stereo Chord Recognition (62 Chord Qualities)

| Dataset | Root | Triad | Seventh | MIREX |
|---|---:|---:|---:|---:|
| RWC 2.0 Pop (5 tracks) | 88.3% | 87.0% | 74.2% | 92.1% |
| GuitarSet Strummed (4 tracks) | 92.7% | 90.4% | 82.3% | 88.3% |
| JazzSAMBA Live Quintet (3 tracks) | 68.0% | 63.7% | 59.1% | 72.7% |

---

## 🚀 Try Aria

### 🌐 Web Studio

Start with **5 free minutes** on sign-up (full songs, no 30-second preview limit). Paid plans start at **$6/month** (billed annually) or **$8/month** for 120 minutes, covering every AudioClear tool.

> 🔗 [Audio to MIDI](https://www.audioclear.app/features/audio-to-midi) · [Audio to Sheet Music](https://www.audioclear.app/features/audio-to-sheet-music) · [Chord Finder](https://www.audioclear.app/features/chord-finder) · [Pricing](https://www.audioclear.app/pricing)

### ⚡ Enterprise API & 🤖 AI Agent Skill

Pay-as-you-go REST API (`https://api.audioclear.app`) with isolated USD billing, direct file uploads up to **1 GB**, and signed webhooks:

| Endpoint | Output | Price |
|---|---|---:|
| `POST /v1/audio-to-midi` | Performance & Quantized MIDI + instrument previews | $0.05 / min |
| `POST /v1/audio-to-sheet-music` | MusicXML 4.0 sheet music + MIDI + instrument previews | $0.08 / min |
| `POST /v1/chord-finder` | Beat-locked chord MusicXML + chord MIDI | $0.02 / min |

```bash
curl -X POST "https://api.audioclear.app/v1/audio-to-sheet-music" \
  -H "Authorization: Bearer $AUDIOCLEAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"audio_url": "https://example.com/song.mp3"}'
```

Install the official Agent Skill for **Claude, Codex, Gemini, Cursor**, and any `SKILL.md`-compatible agent:

```bash
npx skills add AudioClear/skills
```

> 🔗 [Developer Portal](https://www.audioclear.app/developers) · [API Docs](https://www.audioclear.app/developers/docs) · [OpenAPI 3.1](https://www.audioclear.app/api/developers/openapi.json) · [AudioClear/skills](https://github.com/AudioClear/skills)

---

## 📝 Citation & License

```bibtex
@misc{audioclear2026aria,
  title  = {AudioClear Aria: Automatic 63-Instrument Audio-to-MIDI, Sheet Music, and Chord Recognition},
  author = {{AudioClear Team}},
  year   = {2026},
  url    = {https://www.audioclear.app/aria}
}
```

Documentation and benchmark files are [MIT licensed](LICENSE). Model weights and hosted inference belong to [AudioClear](https://www.audioclear.app).
