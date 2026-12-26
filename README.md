[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001120-blue)](https://doi.org/10.82901/nemar.nm001120)

# Simulated Pain in Robotic Orthopaedic Shoulder Rehabilitation

## What this dataset is

BIDS (raw) conversion of the surface EMG recordings in the Zenodo record of the same title. Healthy volunteers performed shoulder rehabilitation exercises with a robotic manipulator and, on an oral cue, acted out pain-related behaviours. No pain was induced. The EMG signals are real recordings; only the pain behaviour is acted.

- 25 participants. Labels run from `sub-01` to `sub-31`; 16 to 20 and 26 are not used, as in the source.
- 7 recordings per participant, 175 BDF files, 3.13 hours in total, one session.
- 4 EMG channels at 4370 Hz: `Anterior_Deltoid`, `Rear_Deltoid`, `Upper_Trapezius`, `Lower_Trapezius`.

The data article reports 15 males and 10 females aged 21-41 years, all right-handed, with no history of musculoskeletal disorders. Sex and age are not given per participant.

## Tasks

| Label | Condition |
|---|---|
| `rest` | seated upright at rest, robot not used |
| `abduction10reps`, `abduction30secs` | shoulder abduction |
| `flexion10reps`, `flexion30secs` | shoulder flexion |
| `rower10reps`, `rower30secs` | scapular retraction ("rower") |

`10reps` is 10 repetitions without a time limit; `30secs` is 30 seconds without a set number of repetitions.

## Events

The 150 movement recordings have an `*_events.tsv` file, with 1110 events in total, all `trial_type` `pain_simulation` (`value` 1). The 25 `rest` recordings have no events and no events file.

Each event lasts as long as the researcher held a button while cueing the participant, so its start and end do not match the behaviour exactly. Participants chose one of three behaviours each time (raising the shoulder, sudden stiffness, or hesitation); the source does not record which one.

## Recording setup

Delsys Trigno Centro system with four wireless Avanti sensors, range +/-5.5 mV. The system applies a 10-850 Hz Butterworth band-pass in hardware that cannot be switched off.

## Conversion

Source files are `Final_Dataset/Subject_NN/**/emg.csv`, which the authors describe as the raw data reorganised into one table per recording. Values were converted from millivolts to volts and written to BDF with MNE-BIDS 0.20.0; no filtering or resampling was applied. All 175 files were compared with the CSV files, and the largest difference is below 0.001 microvolt.

- BDF stores whole one-second records, so each file is padded to the next full second. `RecordingDuration` in `*_emg.json` gives the time of the last source sample, and a `BAD_ACQ_SKIP` annotation in the BDF marks the padding.
- The prefilter text in the BDF headers (0-2185 Hz, 50 Hz notch) was written by the export software. It is not the acquisition filter; use the values in `*_emg.json` and `*_channels.tsv`.

Not converted: the maximum voluntary contraction (MVC) recordings, the rectified and MVC-normalised signals, the statistics files, the PDF plots, the per-sensor files in `Raw_Data`, the sensor placement guide and the blank consent form. They are in the Zenodo record.

## Source

- Dataset: Giulio Besi, Alessandra Fava, Haoxiang Wu, Sara Garavini, Lorenzo Sabattini, Federica Ferraguti. "Simulated Pain in Robotic Orthopaedic Shoulder Rehabilitation". Zenodo, v1. URL: https://zenodo.org/records/21573324 (DOI 10.5281/zenodo.21573324).
- Article: "sEMG dataset of simulated pain-related behaviours for robotic orthopaedic shoulder rehabilitation", Data in Brief, 2026. https://doi.org/10.1016/j.dib.2026.113312

## Ethics

Quoted from the article: "The study was conducted in accordance with the principles of the Declaration of Helsinki. All participants were fully informed about the experimental procedure and provided written informed consent before participation. The experimental procedure was reviewed and approved by the Research Ethics Committee of the University of Modena and Reggio Emilia (Reggio Emilia, Emilia-Romagna, Italy) under protocol number 321,787/2025."

## Licence

CC-BY-4.0, matching the source record. The full text is in `LICENSE`.

## Privacy

The headers and every annotation of all 175 BDF files were read. Patient and recording fields hold only `X` placeholders, the start date is the placeholder 01.01.85, and the only annotation labels are `pain_simulation` and `BAD_ACQ_SKIP`. `acq_time` is `n/a` in every `*_scans.tsv`.

## File layout

- `sub-XX/sub-XX_scans.tsv`
- `sub-XX/emg/`: `*_emg.bdf`, `*_emg.json` and `*_channels.tsv` for each task, plus `*_events.tsv` and `*_events.json` for the six movement tasks
- `participants.tsv`, `participants.json`, `dataset_description.json`, `CHANGES`, `LICENSE`
- `derivatives/neuralreport/`: automated quality-control report
