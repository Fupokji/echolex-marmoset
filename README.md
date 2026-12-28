# EchoLex: relabelled MarmAudio annotations and negative-result report

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Release](https://img.shields.io/badge/release-v1.0-blue.svg)](https://github.com/Fupokji/echolex-marmoset/releases/tag/v1.0)
[![Clips](https://img.shields.io/badge/clips-871%2C045-green.svg)](#contents)

A full-archive search of the MarmAudio common marmoset dataset (871,045 clips)
for unrecognised acoustic units, sub-call components, and combination
patterns — plus a relabelled annotation table for every clip.

## Table of contents

- [Headline result](#headline-result)
- [Contents](#contents)
- [Quick start](#quick-start)
- [Key findings](#key-findings)
- [Source data — cite the originals](#source-data--cite-the-originals)
- [Methods summary (relabelling)](#methods-summary-relabelling)
- [Column definitions](#column-definitions-relabelled_allcsvgz)
- [Usage warnings](#usage-warnings)
- [How to cite](#how-to-cite)
- [AI-assistance disclosure](#ai-assistance-disclosure)
- [Licence](#licence)

## Headline result

**Headline result (negative):** no new discrete call type, no discrete
reusable sub-call component set, and no new combination rule was found.
The 655,822 generic "Vocalization" clips are mostly quiet, partial,
overlapping, or graded versions of known call types, concentrated where
Tsik, Seep and Trill blur into each other. A coherent distinct type at
roughly ≥0.05% of generic clips would very likely have been detected.

## Contents

- `relabelled_all.csv.gz` — predicted label + model-confidence tiers
  (empirically checked against held-out dates) for all
  871,045 clips (see column definitions below). Download from the
  [v1.0 release](https://github.com/Fupokji/echolex-marmoset/releases/tag/v1.0)
  (38 MB, too large for the repo file listing).
- `echolex-report-short.pdf` — 3-page summary report.
- `echolex-full-report.pdf` — 21-page full report (methods, every avenue,
  detection power, loopholes).
- `checksums.sha256` — SHA-256 checksums.

## Quick start

Download `relabelled_all.csv.gz` from the
[v1.0 release](https://github.com/Fupokji/echolex-marmoset/releases/tag/v1.0),
then in Python:

```python
import pandas as pd

df = pd.read_csv("relabelled_all.csv.gz", compression="gzip")
print(df.shape)  # (871045, 18)

# High-confidence relabels of generic clips only (recommended threshold)
generic = df[df["original_label"] == "Vocalization"]
confident = generic[generic["confidence"] >= 0.95]
print(len(confident))  # 156222
print(confident["predicted_label"].value_counts())
```

Keep generic clips below your threshold as their own category — do not
force-label them (see [Usage warnings](#usage-warnings)).

## Key findings

| Question | Result |
|---|---|
| New discrete call type in generic clips? | None found; a coherent type at ≥~0.05% of generic clips would very likely have been detected |
| Discrete reusable sub-call components? | No — shared graded ingredients, no discrete recombined vocabulary |
| New combination / sequence rule? | No — colony-level patterns mostly confirm published work; Trill–Tsik coupling collapses after relabelling / overlap exclusion |
| Tsik–Seep–Trill boundary | Distinct cores with a genuine intermediate zone |
| Relabelling quality | 93.2% accuracy on held-out dates (52,721 clips); Seep weakest (71.1%) |
| Fine-temporal features | Raise classification 90.8% → 96.5%; no discrete motifs survive confound control |
| Dataset warnings | 2022 generic-share regime shift; clip duration leaks the label |

## Source data — cite the originals

This is a derivative analysis. The audio and original annotations are from:

- MarmAudio dataset, Zenodo concept DOI: **10.5281/zenodo.10997563**
- Lamothe, Obliger-Debouche et al. (2025), "A large annotated dataset of
  vocalizations by common marmosets", *Scientific Data* 12:782.
  DOI: **10.1038/s41597-025-04951-8**

No audio is redistributed here; `file_name`/`parent_name` refer to clips in
the original `Vocalizations.zip`.

## Methods summary (relabelling)

Native 96 kHz band-spectrogram representation (64 log bands, 500 Hz–48 kHz
× 64 time frames, per-clip normalised) for all 871,045 clips; logistic
classifier trained on specific-label clips with strict whole-date holdout
(93.2% accuracy on 52,721 held-out-date clips; Seep weakest at 71.1%).
Model-confidence tiers were empirically checked against the original
(model-assigned, noisy) labels on held-out dates: ECE 0.008 against those
labels; tier A (≥0.99) agreed with original labels 99.5% on
held-out dates. True accuracy on generic clips per tier will be lower,
because generic clips are harder and the reference labels contain errors
(expert-review error up to ~21% for Seep).

## Column definitions (`relabelled_all.csv.gz`)

| Column | Meaning |
|---|---|
| `emb_row` | Row in the full-archive embedding index |
| `ann_row` | Row index in MarmAudio `Annotations.tsv` (0-based) |
| `parent_name` | Folder in original `Vocalizations.zip` |
| `file_name` | Clip file name in original archive |
| `original_label` | MarmAudio label (`Vocalization` = generic/unclassified) |
| `predicted_label` | Classifier prediction (one of six specific types) |
| `confidence` | Predicted probability of `predicted_label`, in [0,1] |
| `confidence_tier` | A ≥0.99, B 0.95–0.99, C 0.90–0.95, D 0.75–0.90, E 0.50–0.75, F <0.50 |
| `tier_empirical_agreement_holdout` | Agreement with original labels for that tier on held-out dates |
| `runner_up`, `runner_up_prob` | Second-most-likely label and its probability |
| `margin` | `confidence − runner_up_prob` |
| `outlier_knn_dist`, `outlier_pct` | kNN distance to known-label structure and its percentile |
| `date`, `hour` | Recording date; hour is empty pre-2022 (no timestamps) |
| `era` | `pre-2022` or `2022-2023` (recording/labelling regime) |
| `is_holdout_date` | Whether the clip's date was in the classifier holdout |

## Usage warnings

- **Use confidence ≥ 0.95** (tier A/B; 156,222 generic clips) for downstream
  analysis; ≥0.90 only with a sensitivity check. Keep remaining generic
  clips as their own category — do not force-label them. Only 33.7% of
  generic clips reach ≥0.90; the rest really are ambiguous.
- **Seep caution:** Seep predictions are the least reliable (71.1%
  held-out accuracy; 28.9% disagreement with original labels). Low
  thresholds inflate Seep roughly 10× (0.5% → ~4.7% of all clips).
- **Stratify by era:** generic share jumps ~66% (2021) to ~78–80% (2022)
  with a recording/labelling regime change. Do not pool eras naively.
- **Duration leaks the label** (e.g. 97% of Infant clips are exactly
  0.90 s, a segmentation artefact) — do not use clip duration as a feature
  or evidence.
- Predicted labels inherit errors of the original model-assigned labels;
  they are not human ground truth. No caller identity, behaviour, or
  context exists per clip, so no vocabulary/grammar/meaning claims are
  supported.

## How to cite

If you use the relabelled annotations, cite this repository (see
`CITATION.cff` — GitHub's "Cite this repository" button) **and** the
original MarmAudio dataset and paper:

- MarmAudio dataset, Zenodo concept DOI: 10.5281/zenodo.10997563
- Lamothe, Obliger-Debouche et al. (2025), *Scientific Data* 12:782.
  DOI: 10.1038/s41597-025-04951-8

## AI-assistance disclosure

Analysis code, statistics, literature checks and report drafting were done
by an AI agent (Muse) directed by the student, who set the question,
design decisions and pivots. Negative results and failed validations were
reported before write-up. Anyone assessing this work should treat the AI
as a research assistant whose output the student directed.

## Licence

CC BY 4.0 (see `LICENSE`), matching the original MarmAudio dataset
licence. Cite the original dataset and paper (above) in any reuse.

## Note on the reports

The PDF reports were written before this repository was created and
state that nothing had been submitted or published at that time. This
GitHub repository is the first public release of the relabelled
annotations and reports; no journal submission has been made.
