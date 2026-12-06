[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001221-blue)](https://doi.org/10.82901/nemar.nm001221)

# The architecture of functional brain network modulated by driving under train running noise exposure

BIDS raw EEG dataset converted from all 18 Neuracle NeuSen W `.bdf` recordings across 16 participants in https://doi.gin.g-node.org/10.12751/g-node.8cpchz (doi:10.12751/g-node.8cpchz; associated paper doi:10.1371/journal.pone.0306729).

## Participants and Cohort Details
- **Cohort (`participants.tsv`)**: 16 healthy adult male participants (`sub-01`..`sub-16`, `sex='M'`; `age='n/a'` per participant, reported as 21-25 years old at cohort level in `PMC11326564` Materials and methods).
- **Upstream BDF header anonymization & reuse note**: Raw upstream BDF headers contained placeholder female codes (`F`), reused four internal subject header profiles (`001`..`004`) and recording dates (`2022-11` to `2023-07`) across conditions, whereas all 18 binary BDF data payloads are distinct and correspond to `sub-01`..`sub-16` per GIN README and between-group paper design (`df=3,12`). All 256-byte BDF headers were scrubbed to `X X X X` / `Startdate X X X X` / `01.01.85 00.00.00` with `acq_time='n/a'` in `*_scans.tsv`.

## Recordings, Tasks, and Channel Quality
- **Total duration**: 31.515833 hours (113,457 s) at 1000.0 Hz across 4 acoustic driving noise conditions (`4` subjects each): `driving50dB` (`sub-01..04`), `driving60dB` (`sub-05..08`), `driving70dB` (`sub-09..12`), and `driving80dB` (`sub-13..16`).
- **Multi-run split recordings**: Upstream included `.1.bdf` continuation files for `sub-12` (`run-01` 3.2 min + `run-02` 109.6 min) and `sub-13` (`run-01` 80.7 min + `run-02` 79.8 min), each recorded with identical upstream start timestamps.
- **Absence of event triggers (`events.tsv`)**: Each continuous recording consists of 5 min resting baseline followed by simulated rail transit driving without hardware trigger markers (`TriggerChannelCount=0`); therefore no `*_events.tsv` files are present.
- **Channel montage and bad/railed channels (`*_channels.tsv`)**: All 18 BDFs record 64 channels (59 EEG + 4 EOG + 1 ECG; hardware filter `HP: DC` / `LP: 250 Hz`, `low_cutoff=0.0`, `high_cutoff=250.0`). While `PMC11326564` analyzed 33 scalp EEG channels, several unmounted/unconnected channels in the 64-channel cap were railed constant at `INT24_MIN` (`-8388608`) and are marked `status='bad'` (93/1152 channel-instances = 0.080729): sub-01_task-driving50dB_eeg.bdf (20/64), sub-03_task-driving50dB_eeg.bdf (19/64), sub-07_task-driving60dB_eeg.bdf (16/64), sub-10_task-driving70dB_eeg.bdf (10/64), sub-11_task-driving70dB_eeg.bdf (21/64), sub-13_task-driving80dB_run-01_eeg.bdf (2/64), sub-13_task-driving80dB_run-02_eeg.bdf (5/64).

## Ethics and Licence
- **License**: `CC0-1.0` (matching Creative Commons CC0 1.0 Public Domain Dedication on GIN/DataCite).
- **Ethics approvals**: This study was approved by the Ethics Committee of the Shanghai University of Engineering Science under the approval number: EST-2023-022. All participants were adults and all completed a written informed consent form. (doi:10.1371/journal.pone.0306729, Materials and methods)

## Upstream Exclusions and Derivatives
- **Excluded upstream GIN documentation files**: `README.md`, `LICENSE`, `datacite.yml`.
- **Derivatives (`derivatives/neuralreport/`)**: Sanitized NeuralReport QC suite (`report.html`, `summary.json`, `dataset_description.json`, `README.md`), reporting `recording_hours=31.515833`, `bad_channel_fraction=0.087674`, and `qc_passed=true`.
