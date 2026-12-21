[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001468-blue)](https://doi.org/10.82901/nemar.nm001468)

# fNIRS dataset of Stroop task with block design

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: derivative`, SNIRF 1.1) conversion of the Science Data Bank release *"fNIRS dataset of Stroop task with block design"* (`doi:10.57760/sciencedb.28229`, Version 1, `CC-BY-NC-4.0`; Zeng, 2025; companion paper `doi:10.1117/1.NPh.12.4.045009`, *Neurophotonics* 12(4):045009).

This release contains **45 participants** (`sub-p001`..`sub-p020` in the `decnef` decoded neurofeedback group, `n=20`; `sub-p021`..`sub-p045` in the `sham` group, `n=25`, using anonymized `sub-p###` BIDS subject labels as documented in `participants.json`) and **45 continuous prefrontal fNIRS recordings** (`task-stroop`, 21.153 hours total) from the pretest block-design Stroop session acquired with a Shimadzu LABNIRS system (`25.64 Hz` / `25.641 Hz`, 0.039 s sample step).

- **Channels per recording:** 70 processed hemoglobin channels per recording (35 `NIRSCWHBO` + 35 `NIRSCWHBR` across 35 frontal T-layout source-detector pairs; 12 sources × 12 detectors, 3.0 cm separation, no short channels; 3,150 total channel time series across all 45 runs).
- **Events:** 2,875 Stroop trigger events across 45 `*_events.tsv` files derived from the companion LABNIRS event list `.csv` files (`task-stroop_events.json`).

## Units, Scaling, and Derivative Status

- **Derivative status:** `DatasetType` is `"derivative"` because the upstream ScienceDB release provides already-converted hemoglobin concentration changes (`oxyHb`, `deoxyHb`, `totalHb`; LABNIRS header: `Data Type Hb`, `Smoothed Type None`, `Baseline Method None`) rather than raw optical intensities.
- **Zero rescaling during conversion:** The numerical `oxyHb` (`HbO`) and `deoxyHb` (`HbR`) arrays from the 45 Shimadzu LABNIRS text exports were written verbatim into SNIRF 1.1 (`/nirs/data1`, `dataType 99999`) with **no unit conversion or rescaling applied**; `totalHb` (`HbT = HbO + HbR`) was omitted to avoid redundancy.
- **Units (`n/a`):** Neither the upstream LABNIRS text export headers nor the companion paper (`doi:10.1117/1.NPh.12.4.045009`) explicitly states the physical concentration unit of the exported columns. An earlier revision assumed `mM.cm` based on a generic device convention, which conflicted with observed signal magnitudes (Shimadzu LABNIRS/FOIRE exports are commonly in `mM·mm` rather than `mM·cm`, and absolute concentration calibration is not established by the source). Because the source does not verify absolute physical units, all 45 `*_channels.tsv` files now consistently declare `units = n/a` rather than assuming `mM.cm` or relabeling values as `µM` from magnitude alone.

## Scope and Omitted Upstream Files

- **Included:** All 45 pretest Stroop LABNIRS hemoglobin text exports (converted to SNIRF) and event onsets from the 45 companion `.csv` event lists.
- **Omitted (available at `10.57760/sciencedb.28229`):** Neurofeedback training and posttest/follow-up sessions (not in this ScienceDB record), probe layout file (`SD2329-2.SD`), MATLAB helper files (`Shimadzu2conds.m`, `list4.mat`, `missing_marker.mat`, `template.mat`), and raw `.csv` event files (which contain local acquisition workstation paths in their headers). Optode 3D coordinates are `n/a` in `*_optodes.tsv` (stored as `NaN` in SNIRF) because digitized coordinates are absent from the exported recordings.

## Ethics

Source ethics approval (from companion paper `doi:10.1117/1.NPh.12.4.045009`):

> Medical Ethics Committee of the First Affiliated Hospital of the Fourth Military Medical University (Approval No. KY20243578-1).

## Source and License

- **Source DOI:** `10.57760/sciencedb.28229` (Version 1, https://www.scidb.cn/en/detail?dataSetId=b85f4489b154481fb89319b30d5bca83)
- **Author:** Lingwei Zeng (2025)
- **Companion Publication:** https://doi.org/10.1117/1.NPh.12.4.045009
- **License:** `CC-BY-NC-4.0` (see `LICENSE`)

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, unit/scaling provenance, omitted upstream files, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC-BY-NC-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (45 participants with `group` = `decnef` or `sham`).
- `task-stroop_events.json`: task event column definitions.
- `sub-*/nirs/`: 45 continuous 70-channel 25.64 Hz (`25.641 Hz`) SNIRF recordings with `*_nirs.json`, `*_channels.tsv` (`units = n/a`), `*_optodes.tsv`, and `*_events.tsv`.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary.
