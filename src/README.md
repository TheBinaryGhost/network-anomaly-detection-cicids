# Source Scripts (`src/`)

This benchmark was executed as a notebook workflow; no standalone `.py` modules are included in this release.

## Recommended Modular Refactor (Future Work)

- `src/data_prep.py` — CICIDS2017 ingestion, cleaning, deduplication, and float32 casting
- `src/splits.py` — Protocol A temporal split, Protocol B random split, and LOFO generator
- `src/evaluate.py` — Benign percentile threshold calibration, metric tables, and 5-seed runner
