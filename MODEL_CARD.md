# Model Card: AudioClear Aria

## Model Details

- **Model Name**: AudioClear Aria
- **Developer**: AudioClear ([audioclear.app](https://www.audioclear.app))
- **Release Date**: December 2026
- **Model Type**: Automatic polyphonic audio-to-MIDI transcription, multi-part MusicXML 4.0 sheet music engraving, and stereo chord recognition pipeline
- **Canonical Technical Report**: [https://www.audioclear.app/aria](https://www.audioclear.app/aria)
- **Machine-Readable Report**: [https://www.audioclear.app/aria.md](https://www.audioclear.app/aria.md)
- **Access**: Hosted web studio ([Audio to MIDI](https://www.audioclear.app/features/audio-to-midi), [Audio to Sheet Music](https://www.audioclear.app/features/audio-to-sheet-music), [Chord Finder](https://www.audioclear.app/features/chord-finder)) and [Enterprise REST API](https://www.audioclear.app/developers)

## Capabilities

- **Instruments**: 63 canonical instruments across 9 families (Keys, Guitar, Bass, Strings, Woodwinds, Brass, Voice & Synth, Percussion, Plucked Strings). Supports pure automatic detection or manual selection of up to 16 instruments simultaneously.
- **Expressive MIDI**: Outputs natural unquantized timing, per-note velocity dynamics across 40 to 80 dynamic levels, and piano sustain-pedal CC64 events (routed strictly to Performance MIDI and playback audio while keeping Quantized MIDI and sheet music clean).
- **Chord Recognition**: Decodes 62 stereo chord qualities including major/minor triads, sevenths, extensions, altered voicings, and slash inversions, paired with fretboard-verified 6-string guitar diagrams.
- **Notation & Exports**: Performance MIDI (`.mid`), Quantized MIDI (`.mid`), per-instrument MIDI bundle (`.zip`), MusicXML 4.0 (`.musicxml`) with automatic grand-staff piano splitting, printable PDF scores, and minimum-shift guitar/bass TAB.
- **Turnaround**: 10 to 19 seconds for a typical 3-to-4-minute recording; supports inputs up to 60 minutes (61 minutes / 3,660 seconds via API).

## Benchmark Summary

Evaluated in pure automatic mode on 54 unquantized recordings across 9 public MIR datasets (`mir_eval`):

| Metric | Score | Reference |
|---|---:|---|
| 9-dataset overall macro MIDI accuracy (54 tracks) | 71.4 | vs. Songscription Auto 63.6 / Hybrid 66.0 / Dettato 2.0 66.2 / MuScriptor-L 55.4 |
| 8-dataset pitched macro MIDI accuracy (46 tracks) | 72.9 | vs. Songscription Auto 64.7 / Hybrid 67.4 / Dettato 2.0 68.6 / MuScriptor-L 56.6 |
| Instrument families led (auto mode) | 8 / 8 | Piano, Bass, Guitar, Winds, Strings, Drums, Vocals, Synth & Other |
| 36-class multi-instrument separation F1 (46 tracks) | 69.1 | vs. Songscription Auto 52.5 / Hybrid 53.1 (onset+offset: 56.1 vs. 35.3 / 39.9) |
| Track win rate (46 pitched tracks) | 82.6% (38/46) | vs. Songscription Auto; 80.4% (37/46) vs. Songscription Hybrid |
| ASAP solo piano finger-hold accuracy (auto mode) | 90.5 | vs. Songscription Manual Piano 90.2 / Auto 69.0 |
| ASAP solo piano sustain-pedal playback / frame F1 | 96.3 / 97.3% | 5/5 sweep vs. Songscription Manual 95.2 / Auto 66.2 |
| ASAP solo piano Disklavier velocity MAE | 1.64 (`r = 0.986`) | 5/5 sweep vs. Songscription Manual 1.74 / Auto 28.78 |
| Phantom note hallucinations (66 tracks) | 0 | 0 vocals, 0 guitars, 0 drums, 0 false drum-solo melodies |
| Stereo chord recognition (RWC 2.0 Pop) | 87.0% Triad / 92.1% MIREX | 62 chord qualities |

## Intended Uses & Out-of-Scope Uses

- **Intended uses**: Music production (DAW MIDI import), arrangement and engraving (MuseScore, Sibelius, Finale, Dorico), music education and practice (guitar/bass TAB, piano grand staff, chord charts), and programmatic music information retrieval via API.
- **Out-of-scope uses**: Copyright-infringing redistribution of commercial compositions without authorization. Users must own or hold necessary rights to transcribe submitted recordings.

## Known Limitations

- **Breathy a cappella vocal attacks** (GTSinger): Composite MIDI accuracy ties Songscription (35.6 vs. 35.9), though Aria leads voiced pitch accuracy (73.8% vs. 68.1%) and preserves natural vocal velocity.
- **Isolated solo drum coarse recall** (Groove MIDI): Aria leads fine-grained drum-kit MT3 F1 (58.8 vs. 54.7) with zero false melodic notes, while Songscription retains higher coarse drum grouping and raw onset recall on isolated loops.
- **Dense chamber acoustics & subtle synth pads**: MusicNet chamber scores 62.9 (leading Songscription 59.5, 0.5 below Dettato 2.0 63.4); ambient synth pads remain challenging across all evaluated models (12.2 vs. 5.1).

## Privacy & Data Retention

- Audio files uploaded via the Enterprise API (`POST /v1/uploads`) are stored privately, auto-deleted after 24 hours, and support immediate on-demand deletion (`DELETE /v1/uploads/{upload_id}`).
- Generated API outputs expire and are permanently deleted after 3 days, or immediately on demand via `DELETE /v1/jobs/{job_id}/files`.
