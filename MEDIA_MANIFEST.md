# Media Manifest — stratum-demos v1.0.0

Publication package prepared 2026-12-20. All media derived from qualified
demonstration artifacts; source files preserved unmodified.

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

## Captions & transcripts

| File | Content |
|---|---|
| `captions/demo001_buyer_decision.vtt` | WebVTT, timed to narration beats |
| `captions/econ001_stress_testing.vtt` | WebVTT, timed to narration beats |
| `transcripts/demo001_buyer_decision_transcript.md` | Approved narration text |
| `transcripts/econ001_stress_testing_transcript.md` | Approved narration text |

## Source versions

| Artifact | Provenance |
|---|---|
| demo001_buyer_decision.mp4 | Qualified release `v0.1.0-econ-ui.1`; DEMO-001 (`LIVE_NEO4J_BASELINE_ROLLBACK_EVALUATION`); recorded 2026-12-06, re-encoded without content change |
| econ001_stress_testing.mp4 | Qualified release `v0.1.0-econ-ui.1`; ECON-DEMO-001 baseline `8739af8f…` + rollback counterfactual `6fd57c30…`; recorded 2026-12-06 |
| Narration | Founder-authored scripts (`demo_VO_new.md`, `econ_VO_new.md`); recordings contain no audio track — captions carry the narration text |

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
- **Audio:** none present in either file.
- **Third-party media:** none — screen recordings of the stratum product UI
  plus a generated closing title card; narration text is founder-authored.

## Publication rights

- Media produced from the founder-owned AI-VRM product and demonstration
  environment; no third-party content, stock assets or licensed music.
- Narration scripts authored by the founder; no voice recording included.
- Copyright notice: all rights reserved (see `NOTICE`), pending final
  founder approval of this publication package.
