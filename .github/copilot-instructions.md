## Quick context

This repository contains a single-purpose utility `zequalityMT.py` (Master Tile Quality Gate).
It implements both a CLI (`run_cli`) and a small Tk GUI (`QualityGUI`) to evaluate image "master tiles"
(FITS, PNG, TIFF). The core is `quality_metrics(arr, ...)` which returns a metrics dict and a single
`score` (lower is better). The tool writes `quality_manifest.json` with accepted/rejected lists.

## Big-picture architecture (how things fit together)

- Entrypoint: `zequalityMT.py` — contains:
  - `quality_metrics(arr, ...)` — numpy-based image analysis; returns dict with keys: CC, ED, SC,
    NBR, BU, SDED, CEC, EOC, TRL, CER, score and some params (edge_band, k_sigma, erode_px).
  - `run_cli(paths, ...)` — CLI batch runner that reads images, calls `quality_metrics`, optionally
    moves rejects to `rejected_by_quality/`, and writes `quality_manifest.json`.
  - `QualityGUI` — small Tk interface that calls the same code and shows a preview and progress.

## Important patterns & project-specific conventions

- Edge-friendly scoring: an extra function `_accept_override(m, thr)` relaxes the numeric threshold
  in certain good-coverage cases — do not rely purely on `score <= threshold` to determine
  acceptance without checking `_accept_override` if replicating logic.
- Adaptive weighting: metric weights change based on `EOC` (extended object coverage). When
  modifying `quality_metrics`, preserve or document the EOC-based weight branches.
- Optional dependencies: code runs without Pillow/Astropy/Scipy for degraded results. When present
  they enable FITS support, better edge/star detection, and GUI image handling respectively.
  - If `fits` (astropy) present, `run_cli` will update FITS headers: ZMT_QS, ZMT_QBD, ZMT_EOC, ZMT_TRL, ZMT_CER.

## Integration points & API examples

- Programmatic usage (imported in Python):

  from zequalityMT import quality_metrics, run_cli

  # Run in-process on numpy array (H,W,3 float32 — [0..1])
  m = quality_metrics(arr, edge_band=64, k_sigma=2.5, erode_px=3)
  print(m['score'], m['CC'], m['EOC'])

  # Run a batch from Python and get the manifest dict
  manifest = run_cli(['path/to/tiles'], threshold=0.48, move_rejects=True)

- CLI usage (powershell):

  python zequalityMT.py path\to\folder --threshold 0.48 --move-rejects
  python zequalityMT.py --gui   # launches Tk GUI (requires Tk)

- Output: `quality_manifest.json` is written to the current working directory and contains
  `accepted`, `rejected`, and `scores`.

## Helpful specifics for an AI agent editing this repo

- When changing numeric heuristics, update both `quality_metrics` and `_accept_override` to
  keep behavior consistent. Example variables to touch together: `EOC` threshold ranges and weight dicts.
- Preserve FITS header keys (ZMT_QS, ZMT_QBD, ZMT_EOC, ZMT_TRL, ZMT_CER) if you want downstream
  tools to continue reading quality annotations.
- Performance: `BufferPool` is used to reuse numpy buffers; preserve borrow/release usage to avoid
  memory churn when refactoring heavy loops.

## Files to reference when implementing changes

- `zequalityMT.py` — everything lives here; key functions: `quality_metrics`, `run_cli`, `QualityGUI`.
- `quality_manifest.json` — example output showing expected manifest shape and sample scores.

## Small gotchas

- The CLI will create `rejected_by_quality/` in the common root of provided paths when `--move-rejects`.
- GUI requires `tkinter`; non-Tk builds will still work in CLI-only mode.
- Many advanced metrics use SciPy (gaussian_laplace etc.) — absence falls back to simpler heuristics.

If you want, I can (a) merge this into an existing `.github/copilot-instructions.md` if you have one
elsewhere, (b) add a short example unit test for `quality_metrics`, or (c) create a tiny wrapper that
demonstrates programmatic use on one of the example FITS in `quality_manifest.json`.
