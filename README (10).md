# Mazu maritime heritage — reproducibility materials

Research archive aligned with the V9.1 manuscript (23 December 2026). This study examines the spatial differentiation of Mazu worship, maritime connectivity, and institutional embedding using historical shipping records, temple registries and GIS comparisons.

## Contents

- `SI/`: V9 supplementary information and archived statistical tables, including multiplicity corrections, paired contrasts, uncertainty and shoreline sensitivity.
- `figures/`: archived main and supplementary figures (PNG/PDF); confirm third-party map and derived-data redistribution rights before public release.
- `v9/`: current Python analysis and figure scripts, preserved without analytical changes.
- `archive/`: earlier R/Python workflows, methodological notes and source metadata; historical versions are not the current inferential specification.
- `references/`: all 56 manuscript references and the initial source registry. References are transcribed, not independently revalidated.
- `MANIFEST.csv`: file sizes and SHA-256 checksums.

## Reproduction

Python 3 with packages listed in `requirements.txt` is required for the current workflow. Earlier R scripts are archived for provenance. Exact package versions are not locked. The public archive does not contain all observation-level inputs and is not a standalone end-to-end reproduction package.

For authorized local reproduction, obtain the original V9 private reproduction bundle from the authors, retain its directory structure and run from its `private_reproduction/` directory:

```sh
python -m pip install numpy pandas scipy matplotlib pyproj
python v9/analyze.py
python v9/city_ci.py
python v9/shore.py
python v9/make_figures.py
```

The sequence recomputes incremental analyses from archived V5–V7 inputs; it does not reconstruct every original database. Earlier figure workflows are documented in `archive/`. Archived outputs are supplied for inspection. No fresh statistical rerun was performed during this packaging step.

## Statistical interpretation

Use `SI/S2_all_Holm_tests.csv` and its `holm_p` column for the current correction scheme. `S2_archived_60_NOT_ACTIVE.csv` and archived Holm columns are retained solely for audit. Historical shipping observations are proxies for recorded maritime activity, not complete historical trade routes. Modern shoreline distances do not reconstruct historical coastlines.

## Data sources and rights

See `references/references.md`, `references/source_registry.csv` and `SI/S1_repository_versions.csv`. Third-party raw datasets, observation-level temple records, private reproduction inputs, and third-party article PDFs are excluded. Obtain source data from their providers subject to applicable terms. Public accessibility does not itself establish redistribution permission. The authors should confirm rights for derived tables and maps before publishing this candidate archive. No blanket license is asserted for third-party content; an author-approved code license may be added separately.

## Citation

Cite the associated manuscript and the original data providers. Add the final article DOI and repository release DOI when available.

## AI assistance

See `AI_USE.md`. The authors must confirm the statement and review the code, outputs and manuscript before submission.
