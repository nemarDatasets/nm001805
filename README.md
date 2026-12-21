[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001805-blue)](https://doi.org/10.82901/nemar.nm001805)

# DeGennaro_SleepTalking (Scarpelli et al., 2023)

This repository contains a BIDS-formatted EEG dataset of sleep talking recordings. It contains 12 participants (`sub-01` through `sub-12`) and 22 BrainVision EEG sleep recordings totaling 127.215 hours (127.22 h).

## Cohort and recordings

The recordings are organized as `task-task`. Ten repeat participants have two nights, represented by `run-01` and `run-02`; `sub-05` and `sub-06` each have one night, represented by `run-01`. All recordings are retained in BrainVision format.

There is one documented duration discrepancy: `sub-01` `run-01` has a file duration of `1973.00 s`, whereas `25220 s` is listed for that recording in the upstream `Records.csv` on Figshare. The total reported above is based on the recordings present in this repository.

## Recording specifications

All 22 recordings have 32 channels sampled at 250 Hz (250.0 Hz): 28 EEG channels, 2 EOG channels (`EOG1`, `EOG2`), and 2 EMG channels (`EMG1`, `EMG2`). EEG was recorded with an averaged mastoid reference (`A1`, `A2`). Per the upstream `ExperimentalDescription.txt` on Figshare, channel label `01` corresponds to `O1`.

## De-identification

Participant initials were replaced with pseudonymous BIDS IDs (`sub-01` through `sub-12`). Recording dates in each `sub-*_scans.tsv` file were set to `n/a`; zero dates were also used in the corresponding `.vhdr` and `.vmrk` files.

## Ethics and license

The study was approved by the Institutional Review Board of the Department of Psychology of the Sapienza University of Rome (protocol number `0001288`), was conducted in accordance with the Declaration of Helsinki, and used informed consent. This redistribution is licensed under `CC-BY-4.0`; see [`LICENSE`](LICENSE).

## Provenance and citation

The source dataset is the Figshare record [10.6084/m9.figshare.16950856.v1](https://doi.org/10.6084/m9.figshare.16950856.v1). The upstream `Records.csv` and `ExperimentalDescription.txt` used for provenance and recording interpretation are available on that Figshare record and are not duplicated in this repository.

Please cite the source dataset and the DREAM database paper: [10.1038/s41467-025-61945-1](https://doi.org/10.1038/s41467-025-61945-1).

## Directory layout

```text
.
├── .bidsignore
├── .gitattributes
├── .gitignore
├── .nemar/
│   └── metadata.json
├── .github/
│   └── workflows/...
├── README.md
├── LICENSE
├── CHANGES
├── dataset_description.json
├── participants.tsv
├── participants.json
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
├── sub-01/ ... sub-12/
│   ├── sub-*_scans.tsv
│   └── eeg/
│       ├── *_eeg.eeg
│       ├── *_eeg.vhdr
│       ├── *_eeg.vmrk
│       ├── *_eeg.json
│       └── *_channels.tsv
```

Each participant directory contains the applicable `sub-*_scans.tsv` and one or two BrainVision recordings under `eeg/`, using the corresponding `task-task` and `run-01`/`run-02` BIDS names.
