# AudioClear Aria

**Automatic 63-Instrument Audio-to-MIDI, Sheet Music (MusicXML 4.0 & TAB), and 62-Quality Chord Recognition AI.**

[Technical Report](https://www.audioclear.app/aria) | [Audio to MIDI](https://www.audioclear.app/features/audio-to-midi) | [Audio to Sheet Music](https://www.audioclear.app/features/audio-to-sheet-music) | [Chord Finder](https://www.audioclear.app/features/chord-finder) | [Enterprise API](https://www.audioclear.app/developers) | [Agent Skill](https://github.com/AudioClear/skills) | [llms.txt](https://www.audioclear.app/llms.txt)

<p align="center">
  <a href="https://www.audioclear.app/aria">
    <img src="assets/aria-cover.webp" alt="AudioClear Aria 63-instrument audio-to-MIDI and sheet music benchmark report" width="100%" />
  </a>
</p>

---

## Overview

**AudioClear Aria** is AudioClear's flagship automatic audio-to-MIDI conversion and music transcription model. Aria listens to an audio or video recording once and converts up to **63 canonical instruments** across **9 instrument families** and **62 stereo chord qualities** into editable multi-track MIDI and notation in pure automatic mode, without requiring users to pick a genre or switch between solo-instrument and full-band settings.

Until now, musicians and developers have had to separate solo-instrument transcription from full-band multi-track transcription. Leaving existing models in automatic detection mode often drops solo piano accuracy by more than 20 points, strips sustain-pedal resonance, flattens every drum hit and vocal phrase to uniform velocity 96, or hallucinates phantom notes on silent tracks. Aria unifies solo acoustic fidelity and multi-instrument separation in a single automatic pipeline.

### Key Highlights

- **71.4 overall MIDI accuracy** across 9 public datasets (54 unquantized tracks) in pure automatic mode, leading Songscription Auto (+7.7), Songscription Hybrid (+5.4), Dettato 2.0 (+5.2), and MuScriptor-large (+16.0).
- **8/8 instrument-family sweep**: Leads Piano, Bass, Guitar, Winds, Strings, Drums, Vocals, and Synth/Other in automatic mode.
- **Solo piano precision without manual mode**: **90.5** finger-hold MIDI accuracy, **96.3** sustain-pedal playback (**97.3%** pedal frame F1), and **1.64** Yamaha Disklavier velocity MAE (`r = 0.986`, 5/5 pieces) on ASAP classical recordings.
- **69.1 multi-instrument separation F1 (36-class)** across 46 pitched tracks (vs. 52.5 Songscription Auto / 53.1 Hybrid), winning **38/46 tracks (82.6%)** vs. Auto and **37/46 (80.4%)** vs. Hybrid.
- **Zero phantom notes** across 66 evaluated recordings (0 phantom vocals, 0 phantom guitars, 0 phantom drums, 0 false melodic notes on solo drums).
- **62 stereo chord qualities**: Major/minor triads, sevenths, extensions, altered chords, and slash inversions (87.0% triad / 92.1% MIREX on RWC 2.0 Pop; 90.4% triad / 99.1% rock on GuitarSet).
- **10 to 19 seconds** end-to-end turnaround for a typical 3-to-4-minute song (3x to 5x faster than large autoregressive baselines averaging ~52 s, up to 112 s).
- **6 production export formats per run**: Performance MIDI (natural timing, expressive velocity, sustain pedal), Quantized MIDI, One MIDI per instrument (.zip), MusicXML 4.0, printable PDF sheet music, and minimum-shift Guitar/Bass TAB.

---

## Benchmark Results

All models processed identical audio and were scored using unified `mir_eval` unquantized MIDI evaluation scripts aligned to original recording time. Full machine-readable benchmark tables are available in [`benchmarks/results.json`](benchmarks/results.json) and on the canonical interactive report at [audioclear.app/aria](https://www.audioclear.app/aria).

### 1. All 9 Public Datasets (54 Unquantized Tracks)

<p align="center">
  <img src="assets/chart-overall-accuracy.svg" alt="Overall audio-to-MIDI accuracy across 9 public datasets (54 unquantized tracks)" width="100%" />
</p>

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
| **8-dataset pitched macro (46)** | **72.9** | 64.7 | 67.4 | 68.6 | 56.6 |
| Groove MIDI Solo Drums (8, MT3 F1) | **58.8** | 54.7 | 54.7 | 47.1 | 45.7 |
| **9-dataset overall macro (54)** | **71.4** | 63.6 | 66.0 | 66.2 | 55.4 |

*\*Songscription (Hybrid) uses manual dedicated Piano mode on ASAP solo piano recordings and automatic mode elsewhere. All 54 tracks use unified unquantized MIDI exports.*

---

### 2. Accuracy by Instrument Family (8/8 Sweep, Auto Mode)

<p align="center">
  <img src="assets/chart-instrument-families.svg" alt="Accuracy by instrument family (8/8 sweep) across 54 unquantized tracks in automatic mode" width="100%" />
</p>

| Instrument Family | Evaluation Scope | AudioClear Aria (Auto) | Songscription (Auto) |
|---|---|---:|---:|
| Piano | 16 tracks (ASAP, RWC, Slakh, MusicNet) | **88.5** | 72.4 |
| Bass | 9 tracks (RWC 2.0: 91.2, Slakh2100) | **81.9** | 80.3 |
| Guitar | 18 tracks (GuitarSet, RWC, Slakh) | **72.0** | 67.2 |
| Winds | 17 tracks (Bach10, URMP, MusicNet, RWC) | **69.1** | 47.3 |
| Strings | 18 tracks (Bach10, MusicNet, RWC, Slakh) | **66.2** | 24.7 |
| Drums (all) | 17 tracks (Groove MIDI, RWC, Slakh) | **60.6** | 57.1 |
| Vocals (all) | 12 tracks (RWC pop: 82.4 vs. 74.5, GTSinger) | **51.5** | 50.7 |
| Synth & Other | 7 tracks (RWC 2.0, Slakh2100) | **12.2** | 5.1 |

---

### 3. 36-Class Multi-Instrument Separation F1 & Track Win Rate

Evaluated across all 8 pitched datasets (46 unquantized tracks). On strict onset+offset multi-instrument F1, Aria averages **56.1** vs. Songscription **35.3** (Auto) and **39.9** (Hybrid).

| Dataset | Aria (Auto) | Songscription (Auto) | Songscription (Hybrid)* | Track Wins vs. Auto | Track Wins vs. Hybrid |
|---|---:|---:|---:|---:|---:|
| ASAP Solo Piano (5) | **98.9** | 94.3 | 98.9* | 5/5 | 4/5 |
| RWC 2.0 Full-Band Pop (5) | **47.2** | 42.6 | 42.6 | 5/5 | 5/5 |
| Slakh2100 Studio (4) | **54.1** | 51.5 | 51.5 | 4/4 | 4/4 |
| MusicNet Chamber (5) | **67.0** | 60.0 | 60.0 | 4/5 | 4/5 |
| GuitarSet Acoustic (10) | **89.0** | 86.0 | 86.0 | 7/10 | 7/10 |
| Bach10 Quartets (10) | **76.9** | 3.4 | 3.4 | 10/10 | 10/10 |
| URMP Wind Trio (1) | **94.7** | 56.7 | 56.7 | 1/1 | 1/1 |
| GTSinger A Cappella (6) | 24.8 | **25.5** | **25.5** | 2/6 | 2/6 |
| **8-dataset macro (46)** | **69.1** | 52.5 | 53.1 | **38/46 (82.6%)** | **37/46 (80.4%)** |

---

### 4. ASAP Solo Piano Breakdown (Dynamics & Sustain Pedal)

<p align="center">
  <img src="assets/chart-solo-piano.svg" alt="Solo piano in automatic mode on ASAP classical recordings" width="100%" />
</p>

Against Yamaha Disklavier ground truth, Aria runs in pure automatic mode while capturing soft-to-loud touch dynamics (**1.64** velocity MAE) and **97.3%** sustain-pedal frame F1. Sustain pedal messages are routed exclusively to Performance MIDI and playback audio so Quantized MIDI and sheet music remain uncluttered.

| Piece | Aria (Auto) | SS (Manual) | SS (Auto) | Pedal Playback (Aria / SS Man) | Velocity MAE (Aria / SS Man) |
|---|---:|---:|---:|---:|---:|
| Bach BWV 858 Fugue | **98.3** | 98.0 | 72.3 | **98.3** / 98.0 | **1.10** / 1.12 |
| Beethoven Sonata 5-1 | **92.0** | 91.6 | 73.9 | **98.1** / 97.8 | **1.48** / 1.57 |
| Chopin Etude Op. 10 No. 12 | 89.3 | **89.5** | 74.2 | **95.3** / 94.3 | **2.13** / 2.33 |
| Liszt Etude S.145 No. 2 | **92.0** | 91.7 | 60.2 | **95.2** / 94.4 | **2.08** / 2.21 |
| Rachmaninoff Prelude Op. 23 No. 6 | **80.8** | 80.2 | 64.7 | **94.8** / 91.4 | **1.41** / 1.47 |
| **5-piece average** | **90.5** | 90.2 | 69.0 | **96.3** / 95.2 | **1.64** / 1.74 |

*Note: Songscription (Auto) omits sustain pedal (66.2 playback) and exports flat velocity (MAE 28.78).*

---

### 5. Stereo Chord Recognition (62 Chord Qualities)

Evaluated against manual stereo chord annotations. Dettato 2.0 and MuScriptor-large do not output chord tracks.

| Dataset | Root | Triad | Seventh | MIREX |
|---|---:|---:|---:|---:|
| RWC 2.0 Pop (5 tracks) | 88.3% | 87.0% | 74.2% | 92.1% |
| GuitarSet Strummed (4 tracks) | 92.7% | 90.4% | 82.3% | 88.3% |
| JazzSAMBA Live Quintet (3 tracks) | 68.0% | 63.7% | 59.1% | 72.7% |

*GuitarSet rock triads reach 99.1%.*

---

## Supported 63 Instruments (9 Families)

Aria supports **automatic instrument detection** as well as **manual selection of up to 16 instruments** simultaneously from 63 canonical instruments across 9 families. See [`docs/instruments.md`](docs/instruments.md) for the complete list with exact API slugs.

| Family | Count | Instruments |
|---|---:|---|
| Keys | 9 | Piano, Electric Piano, Organ, Accordion, Harpsichord, Church Organ, Reed Organ, Celesta, Clavinet |
| Guitar | 2 | Acoustic Guitar, Electric Guitar |
| Bass | 3 | Electric Bass, Double Bass, Synth Bass |
| Strings | 5 | Violin, Cello, String Ensemble, Viola, Harp |
| Woodwinds | 17 | Flute, Clarinet, Alto Sax, Tenor Sax, Oboe, Bassoon, Harmonica, Baritone Sax, Recorder, Piccolo, English Horn, Whistle, Ocarina, Soprano Sax, Pan Flute, Shakuhachi, Bagpipe |
| Brass | 6 | Trumpet, Trombone, French Horn, Brass Section, Tuba, Synth Brass |
| Voice & Synth | 5 | Voice, Synth Lead, Synth Pad, Synth Strings, Synth Voice |
| Percussion | 13 | Drums, Timpani, Vibraphone, Marimba, Xylophone, Glockenspiel, Tubular Bells, Music Box, Dulcimer, Kalimba, Steel Drums, Melodic Tom, Synth Drum |
| Plucked Strings | 3 | Banjo, Sitar, Koto |

---

## Known Limitations & Trade-Offs

Even after sweeping all eight instrument families across the 54-track benchmark, three specific sub-metrics remain top priorities for future training cycles:

1. **Breathy a cappella vocal attacks (GTSinger)**: On six soft-breath a cappella clips, overall MIDI accuracy ties Songscription (35.6 vs. 35.9). Underneath the composite score, Aria already leads voiced pitch accuracy (73.8% vs. 68.1%), lowers semitone error, and exports expressive vocal velocity instead of flat 96, while leading clearly on full-band pop vocals (82.4 vs. 74.5) and multilingual Vocadito a cappella.
2. **Isolated solo drum coarse recall vs. kit detail (Groove MIDI)**: Aria leads fine-grained drum-kit classification on solo drums (58.8 vs. 54.7) and full-band pop drums (66.4 vs. 58.3), preserving ghost-note velocity with zero false melodic notes. Songscription still posts higher coarse drum grouping and raw onset recall on isolated solo drum loops.
3. **Dense chamber acoustics and subtle synth pads**: On MusicNet classical chamber recordings, Aria outperforms Songscription on 4 of 5 pieces (62.9 vs. 59.5) while trailing Dettato 2.0 by 0.5 points. On subtle background synth pads, Aria scores more than twice as high as Songscription (12.2 vs. 5.1), though absolute accuracy remains low across every model tested.

---

## Evaluation Methodology

- **Primary 4-way benchmark (54 tracks, 9 public datasets)**: ASAP / MAESTRO Test (5 solo piano), RWC 2.0 Popular (5 full-band pop), Slakh2100 Test (4 unquantized studio multi-instrument), MusicNet Test (5 classical chamber), GuitarSet (10 acoustic guitar across five styles), Bach10 (10 classical quartets), URMP (1 wind trio), GTSinger (6 multi-language a cappella), and Groove MIDI Test (8 solo drums).
- **Unified scoring protocol**: Every model processed identical audio and was evaluated with unified `mir_eval` unquantized MIDI scripts after reversing bar-offset alignment. For Songscription, unquantized RAW MIDI was exported from live web runs in both automatic multi-instrument mode and manual Piano mode.
- **Extended regression suite (66 unique tracks)**: Includes the 12-track multilingual Vocadito a cappella set, the 3-track JazzSAMBA live quintet set, and manual stereo chord annotations.

---

## Access Aria: Web App, Enterprise API & AI Agent Skill

### Web Applications (Free Trial Included)

Try Aria directly in the browser with **5 free minutes** on sign-up (no 30-second preview cap):

- **Audio to MIDI**: [audioclear.app/features/audio-to-midi](https://www.audioclear.app/features/audio-to-midi)
- **Audio to Sheet Music**: [audioclear.app/features/audio-to-sheet-music](https://www.audioclear.app/features/audio-to-sheet-music)
- **Chord Finder**: [audioclear.app/features/chord-finder](https://www.audioclear.app/features/chord-finder)

| Plan | Monthly | Annual | Allowance | Effective Rate |
|---|---:|---:|---:|---:|
| Free | $0 | $0 | 5 min (one-time) | Browser preview |
| Basic | $8 / mo | $6 / mo | 120 min / mo | $0.050–$0.067 / min |
| Pro | $20 / mo | $14 / mo | 400 min / mo | $0.035–$0.050 / min |
| Studio | $40 / mo | $28 / mo | 1,000 min / mo | $0.028–$0.040 / min |

### Enterprise Developer API

Integrate Aria programmatically via the pay-as-you-go REST API (`https://api.audioclear.app`) with isolated USD billing, tiered concurrency, pre-signed direct file uploads (up to 1 GB), and HMAC-SHA256 webhooks:

| Endpoint | Capability | Pay-As-You-Go Price |
|---|---|---:|
| `POST /v1/audio-to-midi` | Multi-track Performance & Quantized MIDI + instrument previews | $0.05 / min |
| `POST /v1/audio-to-sheet-music` | Full MusicXML 4.0 sheet music + MIDI + instrument previews | $0.08 / min |
| `POST /v1/chord-finder` | Beat-locked 62-quality chord sheet MusicXML + chord MIDI | $0.02 / min |

```bash
curl -X POST "https://api.audioclear.app/v1/audio-to-sheet-music" \
  -H "Authorization: Bearer $AUDIOCLEAR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: aria-demo-001" \
  -d '{
    "audio_url": "https://example.com/tracks/song.mp3",
    "audio_format": "mp3"
  }'
```

- Developer Portal: [audioclear.app/developers](https://www.audioclear.app/developers)
- API Reference: [audioclear.app/developers/docs](https://www.audioclear.app/developers/docs)
- OpenAPI 3.1 Spec: [audioclear.app/api/developers/openapi.json](https://www.audioclear.app/api/developers/openapi.json)

### AI Coding Agents (Official Agent Skill)

Install the official AudioClear Agent Skill for Claude, Codex, Gemini, Cursor, and any `SKILL.md`-compatible agent:

```bash
npx skills add AudioClear/skills
```

Repository: [github.com/AudioClear/skills](https://github.com/AudioClear/skills)

---

## Citation

If you reference AudioClear Aria or these benchmark results in research, evaluations, or articles, please cite:

```bibtex
@misc{audioclear2026aria,
  title        = {AudioClear Aria: Automatic 63-Instrument Audio-to-MIDI, Sheet Music, and Chord Recognition},
  author       = {{AudioClear Team}},
  year         = {2026},
  month        = {December},
  url          = {https://www.audioclear.app/aria}
}
```

## License

Documentation, model card, and benchmark metadata in this repository are released under the [MIT License](LICENSE). Model weights and inference services remain proprietary to AudioClear ([audioclear.app](https://www.audioclear.app)).
