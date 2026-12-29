[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000925-blue)](https://doi.org/10.82901/nemar.nm000925)

# Data for: It’s more than Interference: Examining the Neuro-Hemodynamic Correlates of the Flanker Task with functional Near-Infrared Spectroscopy

This BIDS-NIRS dataset contains 26 continuous recordings of raw light intensity from the Eriksen flanker task. Each participant has one SNIRF file, for a total of 16.061 hours. The files contain continuous-wave amplitudes before the paper’s hemoglobin conversion and wavelet filtering.

## Source

Christoph Geißler and Christian Frings (2020). [PsychArchives dataset](https://www.psycharchives.org/handle/20.500.12034/2372), DOI [10.23668/psycharchives.2760](https://doi.org/10.23668/psycharchives.2760). The source version uses the issue year 2020 because PsychArchives lists a single release without a numbered version. This conversion retains the [CC-BY-SA-4.0 licence](LICENSE). The [SPDX text](code/review/CC-BY-SA-4.0.txt) gives the same licence in the SPDX License List format.

Please cite the dataset and the [associated paper](https://doi.org/10.1111/ejn.14708). The authors deposited their task and analysis scripts [separately](https://doi.org/10.23668/psycharchives.2761).

## Scope and participants

PsychArchives lists two files. The converter read the 27 objects in the MATLAB array `rawX` from `Neuro Data Flanker Task.mat`. Two objects had the same subject number, signal samples and stimulus timings. Keeping one copy leaves 26 distinct recordings and 26 participant labels. The paper reports 27 participants and describes two exclusions in section 2.1. The release does not establish which recordings correspond to those exclusions. Use the 26 rows in `participants.tsv` as an inventory of available recordings.

### Source file inventory

The original MATLAB file was removed from this distribution because its object descriptions contained local workstation paths. The 26 converted SNIRF files, their sidecars and event tables remain available.

The companion `Behavioral Data Flanker Task.txt` has 40 rows of summary measures without participant codes, so the converter did not link them to recordings. The conversion also omits auxiliary dictionaries and object descriptions. There is no sourcedata directory or participant lookup table in this revision.

## Acquisition and layout

Section 2.5 of the paper describes a NIRx Medical Technologies LLC NIRSport recording at 7.81 Hz. The stored sample interval of 0.128 seconds gives 7.8125 Hz. Each recording has eight sources and eight detectors forming 18 pairs. Two wavelengths per pair (760 and 850 nm) give 36 amplitude channels. The release does not specify amplitude units.

Each participant’s `nirs` directory includes the SNIRF recording, acquisition JSON, channel and optode tables, coordinate metadata and event table. The millimetre coordinates describe a common probe layout. The source does not specify the coordinate frame. The conversion used the source samples without filtering or resampling. The channel checks in `code/qc/README` flag one recording as an outlier. It remains included. [NeuralReport](derivatives/neuralreport/report.html) summarizes the recordings and their timelines.

## Task and events

`task-flanker` identifies the Eriksen flanker task. Participants responded to a central letter surrounded by identical, compatible, neutral or incompatible flankers. The 49,972 event rows include stimulus, response and other markers. They do not represent 49,972 trials. See `task-flanker_events.json` for the condition key. Channels 4 and 5 mark changes and repetitions of congruency respectively. Channels 10 through 27 retain their original names because their meanings are undocumented. The source includes possible dummy response markers. Durations are recorded as `n/a` because the source does not define the stored duration values.

## Ethics

The [study paper, section 2.1](https://doi.org/10.1111/ejn.14708), states “Further, the local ethical review committee at the University of Trier evaluated and approved the study.” The same section reports written informed consent before examination.

## Channel QC

The channel tables mark 12 of 936 channels as bad across three recordings. In each flagged channel, the signal stayed constant in more than 20% of complete, non-overlapping eight-sample windows (1.024 seconds at 7.8125 Hz). The `status_description` column gives the percentage for each affected channel. All samples remain available. The NeuralReport bad-channel fraction rounds to 0.0128.
