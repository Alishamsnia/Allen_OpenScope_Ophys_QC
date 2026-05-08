# Allen OpenScope Ophys QC

Utilities for reading and quality-checking Allen/AIND OpenScope Mesoscope planar optical physiology sessions.

The repository includes:

- `mesoscope_qc_pipeline.py`: command-line QC pipeline for processed Mesoscope NWB/Zarr sessions in `s3://aind-open-data`.
- `Ophys_initialization.ipynb`: notebook workflow for opening a selected session, inspecting metadata, reading ROI tables, sampling dF/F traces, and optionally running the QC pipeline.
- `requirements_mesoscope_qc.txt`: Python dependencies for the notebook and pipeline.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements_mesoscope_qc.txt
```

## Notebook Workflow

Open `Ophys_initialization.ipynb`, set `SESSION_SOURCE` to the processed session you need, and run the cells in order. The notebook defaults to streaming the processed `pophys.nwb.zarr` from S3, which is usually better for first-pass inspection.

Download a session locally only when you need repeated full-session analysis, image masks, raw/neuropil fluorescence reads, offline work, or more stable performance than S3 streaming.

## Command-Line QC

```bash
python mesoscope_qc_pipeline.py \
  --s3-path s3://aind-open-data/multiplane-ophys_837568_2026-03-05_14-14-51_processed_2026-03-06_11-31-22 \
  --out outputs/837568_20260305_quick \
  --max-frames 10000 \
  --make-plots
```

For full-session metrics, omit `--max-frames`.

## Notes

- Use the processed planar-ophys asset, not the raw asset.
- Large downloaded data, generated outputs, and local virtual environments are ignored by git.
- This repository does not include NWB/Zarr data files.
