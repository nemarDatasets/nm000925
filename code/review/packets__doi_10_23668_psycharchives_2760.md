# Review packet: doi_10_23668_psycharchives_2760

- cid: doi:10.23668/psycharchives.2760 | family: mat | census format: mat | device: unknown | licence: CC-BY-SA-4.0 | census hours  | census participants 
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/doi_10_23668_psycharchives_2760/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/9a0b056f30/scripts/fnirs_bids (commit 9a0b056f30)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/9a0b056f30/scripts/fnirs_bids/configs/doi_10_23668_psycharchives_2760.json

## Gate report
```json
{
 "id": "doi_10_23668_psycharchives_2760",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 781,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 546,
   "warning:JSON_KEY_RECOMMENDED": 235
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 26,
  "ok": 26,
  "data_exact": 26,
  "n_times_ok": 26,
  "time_equal": 26,
  "mne_ok": 26
 },
 "events": {
  "expected": 49972,
  "tsv": 49972,
  "src_stim_rows": 49972,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 163,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 163,
 "bytes": 140580016,
 "subjects": 26,
 "hours": 16.061,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'duplicates_by_fingerprint': 0}; selected 26; ok 26; fail 0; subjects 26 (census measured unknown); hours 16.061; subject rules {'regex': 26}
- errors: 0
- first and last recordings (of 26):
  - {"bids": "sub-01/nirs/sub-01_task-flanker_nirs.snirf", "n_times_src": 17824, "n_times_out": 17824, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 1922, "events_tsv": 1922, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 2281.47, "pos_dim": 0, "mne_ok": true, "notes": ["wavelength channels (link types [760.0, 850.0] nm) as released by the NIRS toolbox", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-02/nirs/sub-02_task-flanker_nirs.snirf", "n_times_src": 17434, "n_times_out": 17434, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 1922, "events_tsv": 1922, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 2231.55, "pos_dim": 0, "mne_ok": true, "notes": ["wavelength channels (link types [760.0, 850.0] nm) as released by the NIRS toolbox", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-03/nirs/sub-03_task-flanker_nirs.snirf", "n_times_src": 16804, "n_times_out": 16804, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 1922, "events_tsv": 1922, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 2150.91, "pos_dim": 0, "mne_ok": true, "notes": ["wavelength channels (link types [760.0, 850.0] nm) as released by the NIRS toolbox", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-36/nirs/sub-36_task-flanker_nirs.snirf", "n_times_src": 17817, "n_times_out": 17817, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 1922, "events_tsv": 1922, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 2280.58, "pos_dim": 0, "mne_ok": true, "notes": ["wavelength channels (link types [760.0, 850.0] nm) as released by the NIRS toolbox", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-37/nirs/sub-37_task-flanker_nirs.snirf", "n_times_src": 16876, "n_times_out": 16876, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 1922, "events_tsv": 1922, "events_from": "reader_stim", "fs": 7.8125, "duration_s": 2160.13, "pos_dim": 0, "mne_ok": true, "notes": ["wavelength channels (link types [760.0, 850.0] nm) as released by the NIRS toolbox", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 36}}
- aggregates over recordings: {'data_exact': 26, 'time_equal': 26, 'mne_ok': 26, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 26, 'events_from_reader_stim': 26}

## Tree (top level + first subject; tree total 163 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-08
- sub-09
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-17
- sub-18
- sub-19
- sub-20
- sub-21
- sub-22
- sub-25
- sub-29
- sub-30

## dataset_description.json
```
{
  "Name": "Prefrontal fNIRS during a flanker task in 26 adults (Geissler et al. 2020)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-SA-4.0",
  "Authors": [
    "Geißler, Christoph",
    "Frings, Christian"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.23668/psycharchives.2760",
    "https://www.psycharchives.org/handle/20.500.12034/2372",
    "https://doi.org/10.1111/ejn.14708"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "9a0b056f30",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.23668/psycharchives.2760",
      "URL": "https://www.psycharchives.org/handle/20.500.12034/2372"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1111/ejn.14708)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-08
sub-09
sub-11
sub-12
sub-13
sub-14
sub-15
sub-17
sub-18
sub-19
sub-20
sub-21
sub-22
sub-25
sub-29
sub-30
sub-31
sub-33
sub-34
sub-35
sub-36
sub-37

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Data for: It’s more than Interference: Examining the Neuro-Hemodynamic Correlates of the Flanker Task with functional Near-Infrared Spectroscopy

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Source

- Repository: psycharchives (doi:10.23668/psycharchives.2760)
- Dataset DOI: https://doi.org/10.23668/psycharchives.2760
- URL: https://www.psycharchives.org/handle/20.500.12034/2372
- Creators (repository metadata): Geißler, Christoph; Frings, Christian
- Publication year: 2020
- Licence stated by the source: CC-BY-SA-4.0
- Associated paper: doi:10.1111/ejn.14708 (It is more than interference: Examining the neurohemodynamic correlates of the flanker task with functional near-infrared spectroscopy) [repository metadata (unknown)]

## Contents of this copy

- Recordings converted: 26 of 26 selected (table files in the release); subjects: 26; total duration: 16.061 h.
- fNIRS recording files found by the census, by format: {}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'': 1}. They stay available from the source repository.
- Not converted: 'Behavioral Data Flanker Task.txt' (per-participant mean reaction times and accuracies per flanker condition, 40 rows without participant codes, so not linkable to the fNIRS recordings); object 19 of rawX (exact duplicate of object 9, see subjects_evidence); the auxiliary channel dictionary of each object; the probe optode coordinates (a template layout, see known_gaps). The object description field (the authors' local file path) is not carried. The authors' code (E-Prime experiment, NIRS toolbox pipeline, SPSS syntax) is a separate PsychArchives record (doi:10.23668/psycharchives.2761).
- Tasks (BIDS task labels): flanker.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 936}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 26 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.

## Conversion

- NIRS toolbox nirs.core.Data objects (MATLAB .mat, one object per recording, read with mat-io) were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. 8 sources x 8 detectors, 18 source-detector pairs x 2 wavelengths = 36 channels per recording (probe.link of every object). Source/detector indices are those of the NIRS toolbox probe link table; no positions are stored (optodes n/a). Events are the stimulus groups stored in each object (onset, duration, amplitude).
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 26 of 26 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: stimulus names mapped to one spelling per trigger code (dataset config trial_type_map); wavelength channels (link types [760.0, 850.0] nm) as released by the NIRS toolbox.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 760, 850 | release data: probe.link 'type' column of every nirs.core.Data object in 'Neuro Data Flanker Task.mat' (variable rawX; inspection Job g3c-pa2760-insp3) | link types ['760.0', '850.0'] in all 27 objects, 36 link rows (18 source-detector pairs x 2 wavelengths) | stated |
| Sampling frequency (Hz) | 7.8125 | release data: time vector of every nirs.core.Data object (inspection Job g3c-pa2760-insp3) | time step 0.128000 s in all 27 objects (min = max = median), 1/0.128 = 7.8125 Hz | stated |
| Channel kinds | raw CW light intensity at 760 and 850 nm (SNIRF dataType 1), unit not stated | release data (probe.link types are wavelengths; values 1e-7 to 1.79, all positive) and the authors' pipeline psycharchives.2761 'NIRS Toolbox Processing Pipe... | %Convert raw electrical data into optical density j = nirs.modules.OpticalDensity(j); ... j = nirs.modules.BeerLambertLaw(j); %Create object with blood types hb = j.run(rawX); | stated |
| Channel layout | 8 sources, 8 detectors, 18 source-detector pairs (36 channels), prefrontal | release data: probe.link of every object (source 1-8, detector 1-8, 18 pairs); abstract (Geissler, Hofmann & Frings 2020, Eur J Neurosci 52:3022, doi:10.1111... | we found the standard conflict effect at the transition of superior and middle frontal gyrus | stated |


## Known issues

- The release holds object 9 (subject 13) twice (objects 9 and 19, identical); only one copy is converted. A group analysis of the released array as is would count this participant twice.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.

## Events

- 49972 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Events are the NIRS toolbox stimulus groups stored in each object (stim_channel1 ... stim_channel27, onsets in seconds on the recording time axis). Names follow the authors' analysis script (psycharchives.2761, 'NIRS Toolbox Processing Pipeline for Neuro Data of Flanker Task', RenameStims): stim_channel1 = A_Correct_Response, stim_channel2 = B_False_Response, stim_channel3 = C_Missing_Response, stim_channel6 = F_Identical_Flanker, stim_channel7 = G_Compatible_Flanker, stim_channel8 = H_Neutral_Flanker, stim_channel9 = I_Incompatible_Flanker (written as correct_response, false_response, missing_response, identical_flanker, compatible_flanker, neutral_flanker, incompatible_flanker). The released E-Prime script (psycharchives.2761, 'ePrime Code for Flanker-Task') sends trigger 6/7/8/9 with the flanker display by trial type, 1 (correct) / 2 (false) / 3 (
```
## sample sub-01/nirs/sub-01_task-flanker_nirs.json
```
{
  "TaskName": "flanker",
  "SamplingFrequency": 7.8125,
  "NIRSChannelCount": 36,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 2281.47,
  "RecordingType": "continuous",
  "FactsProvenance": {
    "wavelengths": {
      "Value": [
        760,
        850
      ],
      "Confidence": "stated",
      "Source": "release data: probe.link 'type' column of every nirs.core.Data object in 'Neuro Data Flanker Task.mat' (variable rawX; inspection Job g3c-pa2760-insp3)",
      "Quote": "link types ['760.0', '850.0'] in all 27 objects, 36 link rows (18 source-detector pairs x 2 wavelengths)"
    },
    "sampling_frequency": {
      "Value": 7.8125,
      "Confidence": "stated",
      "Source": "release data: time vector of every nirs.core.Data object (inspection Job g3c-pa2760-insp3)",
      "Quote": "time step 0.128000 s in all 27 objects (min = max = median), 1/0.128 = 7.8125 Hz"
    },
    "channel_kinds": {
      "Value": "raw CW light intensity at 760 and 850 nm (SNIRF dataType 1), unit not stated",
      "Confidence": "stated",
      "Source": "release data (probe.link types are wavelengths; values 1e-7 to 1.79, all positive) and the authors' pipeline psycharchives.2761 'NIRS Toolbox Processing Pipeline for Neuro Data of Flanker Task', which converts the released rawX to optical density and then hemoglobin",
      "Quote": "%Convert raw electrical data into optical density  j = nirs.modules.OpticalDensity(j); ... j = nirs.modules.BeerLamber
```
## sample sub-01/nirs/sub-01_task-flanker_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D2 760	NIRSCWAMPLITUDE	S2	D2	760.0	n/a	good
S2_D2 850	NIRSCWAMPLITUDE	S2	D2	850.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S3_D4 760	NIRSCWAMPLITUDE	S3	D4	760.0	n/a	good
S3_D4 850	NIRSCWAMPLITUDE	S3	D4	850.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	850.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D5 850	NIRSCWAMPLITUDE	S5	D5	850.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S5_D6 850	NIRSCWAMPLITUDE	S5	D6	850.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D5 850	NIRSCWAMPLITUDE	S6	D5	850.0	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	n/a	good
S6_D6 850	NIRSCWAMPLITUDE	S6	D6	850.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D6 850	NIRSCWAMPLITUDE	S7	D6	850.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S7_D7 850	NIRSCWAMPLITUDE	S7	D7	850.0	n/a	good
S7_D8 760	NIRSCWAMPLITUDE	S7	D8	
```
## sample sub-01/nirs/sub-01_task-flanker_events.tsv
```
onset	duration	trial_type	value
12.672	n/a	false_response	1.0
19.072	n/a	missing_response	1.0
443.392	n/a	incompatible_flanker	1.0
443.42	n/a	stim_channel5	1.0
443.42	n/a	stim_channel26	1.0
443.436	n/a	stim_channel25	1.0
444.16	n/a	false_response	1.0
447.26	n/a	stim_channel4	1.0
447.26	n/a	stim_channel26	1.0
447.276	n/a	stim_channel22	1.0
447.36	n/a	identical_flanker	1.0
448.896	n/a	correct_response	1.0
452.14	n/a	stim_channel12	1.0
452.224	n/a	neutral_flanker	1.0
452.252	n/a	stim_channel4	1.0
452.252	n/a	stim_channel27	1.0
452.736	n/a	correct_response	1.0
457.6	n/a	neutral_flanker	1.0
457.628	n/a	stim_channel5	1.0
457.628	n/a	stim_channel27	1.0
457.644	n/a	stim_channel20	1.0
458.112	n/a	correct_response	1.0
460.928	n/a	incompatible_flanker	1.0
460.956	n/a	stim_channel4	1.0
460.956	n/a	stim_channel27	1.0
460.972	n/a	stim_channel21	1.0
461.568	n/a	correct_response	1.0
465.408	n/a	compatible_flanker	1.0
465.436	n/a	stim_channel4	1.0
465.436	n/a	stim_channel26	1.0
465.452	n/a	stim_channel23	1.0
465.92	n/a	correct_response	1.0
469.248	n/a	incompatible_flanker	1.0
469.276	n/a	stim_channel4	1.0
469.276	n/a	stim_channel27	1.0
469.292	n/a	stim_channel17	1.0
469.76	n/a	false_response	1.0
472.62	n/a	stim_channel24	1.0
472.704	n/a	neutral_flanker	1.0
472.732	n/a	stim_channel4	1.0
472.732	n/a	stim_channel27	1.0
473.216	n/a	correct_response	1.0
477.056	n/a	incompatible_flanker	1.0
477.084	n/a	stim_channel4	1.0
477.084	n/a	stim_channel27	1.0
477.1	n/a	stim_channel21	1.0
477.568	n/a	correct
```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
