# SourceScores

**Clinical scores with their sources attached.** A single-file, offline-capable library of clinical risk calculators in which every formula is pinned to its primary publication and every implementation proves itself against worked test vectors each time the page loads.

**Live site:** https://nirokumar21-jpg.github.io/sourcescores/

## Why

Most online clinical calculators are closed-source, online-only, and unverifiable: there is no way to check that the implementation matches the published equation. SourceScores inverts that. For each score, the page carries:

- the **primary citation** (with DOI/PMID where available),
- the **criteria as published**, quoted beside the inputs,
- **worked test vectors** — including values anchored to the source papers themselves (e.g. NHFS predicted 30-day mortality of ~0.7% at score 0 and ~45% at score 10, per Moppett et al. 2012) — which re-run live in the browser on every page load.

If any vector fails, the affected calculator flags itself and tells you not to use it. The whole site is one HTML file: view source to audit any formula.

## Included scores (v1.0)

Wells (DVT), Wells (PE), CHA₂DS₂-VASc, HAS-BLED, qSOFA, Glasgow Coma Scale, Nottingham Hip Fracture Score, Revised Cardiac Risk Index, Ottawa Ankle Rules, Alvarado, Centor/McIsaac, Cockcroft–Gault creatinine clearance.

## Use

Open the live site, or download `index.html` and open it in any browser — it works fully offline, needs no account, and sends no data anywhere.

**For trained clinicians. Decision support only** — it does not replace clinical judgment, local policy, or the cited sources, and it is not intended for patient self-management.

## Contributing / corrections

Spotted a discrepancy with a primary source? Open an issue citing the publication and the exact figure. Corrections to formulas or thresholds are only accepted with a primary citation; every change must keep all self-test vectors passing.

## Licence

MIT. Cited scores and their thresholds belong to their original publications, cited in full within the tool.
