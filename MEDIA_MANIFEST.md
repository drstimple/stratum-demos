# Media Manifest — stratum-demos v1.0.1

Publication package prepared 2026-12-20. All media derived from qualified
demonstration artifacts; source files preserved unmodified.

## Videos — v1.0.1 (narrated, current)

| File | Duration | Resolution | Codec | Audio | SHA-256 |
|---|---|---|---|---|---|
| `videos/demo001_buyer_decision_narrated.mp4` | 84.00 s | 1280x800 | h264 | AAC-LC 48 kHz mono | `71f72609b15bbf6785bee5e1791ac0c41b47f82ed9bbfd008460c140b24ecba9` |
| `videos/econ001_stress_testing_narrated.mp4` | 84.20 s | 1280x800 | h264 | AAC-LC 48 kHz mono | `99c7895dc6bfd256afe6416e709322031eee7ab70b2a491f2cfd3355382fae45` |

Narration: Azure AI Speech `en-GB-SoniaNeural` (paid tier, commercial use),
natural speech rate, synchronized to on-screen evidence within ~1 s via
chapter placement and controlled visual holds. Full chapter-to-evidence map,
render manifests and browser playback results (Chrome + Safari PASS) are
recorded in the STRATUM-COM-001B qualification record (private workspace).

## Videos — v1.0.0 (preserved)

## Videos

| File | Duration | Resolution | Codec | Audio | SHA-256 |
|---|---|---|---|---|---|
| `videos/demo001_buyer_decision.mp4` | 61.92 s | 1280x800 | h264 | none | `361291542e20167892075c9ba199730d350deacb84c814c7590b9411f21deca2` |
| `videos/econ001_stress_testing.mp4` | 59.76 s | 1280x800 | h264 | none | `f75055f27d70bb361969b1a3120278946f0d636b3d0026de0cccf0599dcc4ad7` |

## Thumbnails

| File | Source frame |
|---|---|
| `thumbnails/demo001_buyer_decision_poster.jpg` | demo001 @ 3s — decision summary |
| `thumbnails/demo001_buyer_decision_g008.jpg` | demo001 @ 26s — dependency challenge + customer report |
| `thumbnails/econ001_stress_testing_poster.jpg` | econ001 @ 4s — baseline economic exposure |
| `thumbnails/econ001_stress_testing_counterfactual.jpg` | econ001 @ 44s — applied counterfactual |
| `thumbnails/demo001_buyer_decision_narrated_poster.jpg` | narrated @ 42s — reassessed decision table (counterfactual source) |
| `thumbnails/demo001_buyer_decision_narrated_challenge.jpg` | narrated @ 48s — G-008 challenge + customer report |
| `thumbnails/econ001_stress_testing_narrated_margin.jpg` | narrated @ 35s — exit-margin hold (60d/90d/−30d) |
| `thumbnails/econ001_stress_testing_narrated_svg.jpg` | narrated @ 54s — shared-dependency diagram |
| `thumbnails/econ001_stress_testing_narrated_card.jpg` | narrated @ 76s — stratum closing card |

## Captions & transcripts

| File | Content |
|---|---|
| `captions/demo001_buyer_decision.vtt` | WebVTT, timed to narration beats (v1.0.0) |
| `captions/econ001_stress_testing.vtt` | WebVTT, timed to narration beats (v1.0.0) |
| `captions/demo001_buyer_decision_narrated.vtt` | WebVTT, measured chapter timings vs narrated video (v1.0.1) |
| `captions/econ001_stress_testing_narrated.vtt` | WebVTT, measured chapter timings vs narrated video (v1.0.1) |
| `transcripts/demo001_buyer_decision_transcript.md` | Approved narration text (v1.0.0) |
| `transcripts/econ001_stress_testing_transcript.md` | Approved narration text (v1.0.0) |
| `transcripts/demo001_buyer_decision_narrated_transcript.md` | stratum-branded narration text (v1.0.1) |
| `transcripts/econ001_stress_testing_narrated_transcript.md` | stratum-branded narration text (v1.0.1) |

## Source versions

| Artifact | Provenance |
|---|---|
| demo001_buyer_decision.mp4 | Qualified release `v0.1.0-econ-ui.1`; DEMO-001 (`LIVE_NEO4J_BASELINE_ROLLBACK_EVALUATION`); recorded 2026-12-06, re-encoded without content change |
| econ001_stress_testing.mp4 | Qualified release `v0.1.0-econ-ui.1`; ECON-DEMO-001 baseline `8739af8f…` + rollback counterfactual `6fd57c30…`; recorded 2026-12-06 |
| Narration | Founder-authored scripts (`demo_VO_new.md`, `econ_VO_new.md`), stratum-branded per STRATUM-COM-001B (`stratum_VO_demo001.md` v3, `stratum_VO_econ001.md` v3); Azure `en-GB-SoniaNeural` paid-tier synthesis; v1.0.0 recordings contain no audio track — v1.0.1 embeds the narrated mix |

## Disclosure inspection (pre-publication)

- **Streams/metadata:** single h264 video stream per file; no audio, no
  embedded captions; encoder tags only (Lavc/Lavf); no filenames, paths,
  usernames or identifying metadata.
- **Frames (sampled across both videos):** all supplier names, values and
  scenario data are fictional fixture content; no credentials, customer
  information, private URLs, or private repository identifiers visible.
- **Known visible internal-style strings (synthetic, reviewed, accepted):**
  scenario labels `DEMO-001`, `ECON-DEMO-001`, dependency node label
  `DEP-E1-SHARED`, assessment mode string
  `LIVE_NEO4J_BASELINE_ROLLBACK_EVALUATION`, canonical digest prefix
  `8739af8f3481…`. All are fictional-fixture content shipped in the
  application UI itself; none are credentials or customer data.
- **Audio:** v1.0.0 files carry no audio track; v1.0.1 files carry synthesized
  narration only (Azure `en-GB-SoniaNeural`, paid tier — commercial use
  permitted). No recorded voices, no background audio, no third-party content.
- **Third-party media:** none — screen recordings of the stratum product UI
  plus a generated closing title card; narration text is founder-authored.

## Publication rights

- Media produced from the founder-owned AI-VRM product and demonstration
  environment; no third-party content, stock assets or licensed music.
- Narration scripts authored by the founder; voice is licensed commercial
  speech synthesis (Microsoft Azure AI Speech paid tier), not a recorded voice.
- Copyright notice: all rights reserved (see `NOTICE`).
