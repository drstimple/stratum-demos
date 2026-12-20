# stratum demos

Approved commercial demonstration videos for **stratum** — deterministic
AI vendor-risk assessment built on the AI-VRM engine.

Every assessment shown is a live, deterministic evaluation against a
fictional graph. No generative AI is used, no customer data appears, and
counterfactual exploration runs inside rolled-back transactions that never
alter the underlying assessment.

## Demonstrations

### Buyer Decision — *"Understand the decision behind the decision."*

<img src="thumbnails/demo001_buyer_decision_poster.jpg" alt="AI-VRM Buyer Decision" width="640">

Three fictional candidate suppliers are evaluated against hard buyer
requirements — modeled fit, first-year switching cost, evidence state and
portfolio recommendation. The walkthrough shows live re-evaluation when a
primary supplier is removed, a switching assumption changes, and an
independent-failure-domain requirement is introduced, finishing with the
customer-facing decision report.

| | |
|---|---|
| Duration | 62 s |
| Video | [`videos/demo001_buyer_decision.mp4`](videos/demo001_buyer_decision.mp4) — [download](https://github.com/drstimple/stratum-demos/releases/download/v1.0.0/demo001_buyer_decision.mp4) |
| Captions | [`captions/demo001_buyer_decision.vtt`](captions/demo001_buyer_decision.vtt) |
| Transcript | [`transcripts/demo001_buyer_decision_transcript.md`](transcripts/demo001_buyer_decision_transcript.md) |

### Dependency Stress Testing — *"Assess the viability of dependency."*

<img src="thumbnails/econ001_stress_testing_poster.jpg" alt="AI-VRM Dependency Stress Testing" width="640">

An economic dependency scenario: a supplier price increase drives annualized
exposure and budget exceedance, while a 60-day exit window against a 90-day
required transition produces a 30-day continuity gap. The walkthrough
applies a bounded counterfactual price assumption — producing its own
digest, distinct from the released assessment — then resets to the released
baseline.

| | |
|---|---|
| Duration | 60 s |
| Video | [`videos/econ001_stress_testing.mp4`](videos/econ001_stress_testing.mp4) — [download](https://github.com/drstimple/stratum-demos/releases/download/v1.0.0/econ001_stress_testing.mp4) |
| Captions | [`captions/econ001_stress_testing.vtt`](captions/econ001_stress_testing.vtt) |
| Transcript | [`transcripts/econ001_stress_testing_transcript.md`](transcripts/econ001_stress_testing_transcript.md) |

## Integrity

SHA-256 hashes, durations and provenance for every asset are recorded in
[`MEDIA_MANIFEST.md`](MEDIA_MANIFEST.md). Verify a download with:

```bash
shasum -a 256 demo001_buyer_decision.mp4
```

## Disclosure

All supplier names, contract values, dependencies and assessment outputs in
these videos are **fictional demonstration data**. Nothing shown is a real
supplier, a real assessment of a real supplier, or procurement advice.

## Copyright

All rights reserved. See [`NOTICE`](NOTICE).
