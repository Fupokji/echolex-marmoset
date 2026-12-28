# Contributing

Issues and pull requests are welcome.

## Ground rules

- **Derived predictions are not ground truth.** The annotations in this
  repository are model predictions with model-confidence tiers
  (empirically checked against held-out dates), derived from the
  original MarmAudio labels, which are themselves model-assigned.
  Please do not describe them as corrected or human-verified labels.
- **No personal data.** Do not include names, email addresses, or other
  personal information in issues, pull requests, or commits.
- **Cite the originals.** Any reuse should cite the MarmAudio dataset
  (DOI: 10.5281/zenodo.10997563) and paper
  (DOI: 10.1038/s41597-025-04951-8). No audio is redistributed here.
- **Usage warnings apply.** See the README before using the
  annotations: use confidence ≥ 0.95, treat Seep predictions
  cautiously, stratify by era, and do not use clip duration as a
  feature.

## Reporting problems

Open an issue with the bug-report template. Include which file/release
you used, what you expected, and what you found. For suspected label
errors, include example `file_name` values and confidence tiers.
