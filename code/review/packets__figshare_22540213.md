# Review packet: figshare_22540213

- cid: figshare:22540213 | family: nirx | census format: nirx | device: NIRx | licence: CC-BY-4.0 | census hours 3.81 | census participants 18
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_22540213/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids (commit fc1fc6c232)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids/configs/figshare_22540213.json

## Gate report
```json
{
 "id": "figshare_22540213",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1532,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1368,
   "warning:JSON_KEY_RECOMMENDED": 163,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 72,
  "ok": 72,
  "data_exact": 72,
  "n_times_ok": 72,
  "time_equal": 72,
  "mne_ok": 72
 },
 "events": {
  "expected": 288,
  "tsv": 288,
  "src_stim_rows": 288,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 330,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 330,
 "bytes": 33843813,
 "subjects": 18,
 "hours": 3.812,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirx; formats seen {'nirx': 72, 'duplicates_by_fingerprint': 0}; selected 72; ok 72; fail 0; subjects 18 (census measured 18); hours 3.812; subject rules {'auto:census': 72}
- errors: 0
- first and last recordings (of 72):
  - {"bids": "sub-01/nirs/sub-01_task-unknown_run-1_nirs.snirf", "n_times_src": 745, "n_times_out": 745, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 4, "events_tsv": 4, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 190.72, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted", "NIRx hdr markers are start/end pairs of one code: one event per pair, duration = end - start"], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-01/nirs/sub-01_task-unknown_run-2_nirs.snirf", "n_times_src": 740, "n_times_out": 740, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 4, "events_tsv": 4, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 189.44, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted", "NIRx hdr markers are start/end pairs of one code: one event per pair, duration = end - start"], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-01/nirs/sub-01_task-unknown_run-3_nirs.snirf", "n_times_src": 743, "n_times_out": 743, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 4, "events_tsv": 4, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 190.208, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted", "NIRx hdr markers are start/end pairs of one code: one event per pair, duration = end - start"], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-09/nirs/sub-09_task-unknown_run-3_nirs.snirf", "n_times_src": 745, "n_times_out": 745, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 4, "events_tsv": 4, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 190.72, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted", "NIRx hdr markers are start/end pairs of one code: one event per pair, duration = end - start"], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-09/nirs/sub-09_task-unknown_run-4_nirs.snirf", "n_times_src": 745, "n_times_out": 745, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 4, "events_tsv": 4, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 190.72, "pos_dim": 0, "mne_ok": true, "notes": ["NIRx export: events from hdr; positions (probeInfo.mat) not converted", "NIRx hdr markers are start/end pairs of one code: one event per pair, duration = end - start"], "types": {"NIRSCWAMPLITUDE": 52}}
- aggregates over recordings: {'data_exact': 72, 'time_equal': 72, 'mne_ok': 72, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 72, 'events_from_reader_stim': 72}

## Tree (top level + first subject; tree total 330 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17
- sub-18
- task-unknown_events.json
- sub-01/nirs/sub-01_task-unknown_run-3_nirs.snirf

## dataset_description.json
```
{
  "Name": "fNIRS Scans",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Montero, Samuel"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.22540213.v1",
    "https://figshare.com/articles/dataset/fNIRS_Scans/22540213"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "fc1fc6c232",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.22540213.v1",
      "URL": "https://figshare.com/articles/dataset/fNIRS_Scans/22540213"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12
sub-13
sub-14
sub-15
sub-16
sub-17
sub-18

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
# fNIRS Scans

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

The data set is provided in the native NIRStar format (.wl1 and .wl2 file

## Source

- Repository: figshare (figshare:22540213)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.22540213.v1
- URL: https://figshare.com/articles/dataset/fNIRS_Scans/22540213
- Creators (repository metadata): Montero, Samuel
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)

## Contents of this copy

- Recordings converted: 72 of 72 selected (nirx files in the release); subjects: 18; total duration: 3.812 h.
- fNIRS recording files found by the census, by format: {'nirx': 72}. Only the nirx files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'matlabdrivetag': 378, 'mat': 141}. They stay available from the source repository.
- Per run, the NIRx probeInfo.mat (NIRStar template-head optode positions), nirsInfo.mat, NIRSlab exportData text files (oxy-, deoxy-, total Hb and O2sat), Detectors and Conditions folders (including a second .evt copy), .inf (NIRStar subject-information form), .set, .tpl, .avg, .dat and _config.txt files are not converted; they stay available from the source.
- Tasks (BIDS task labels): unknown.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 3744}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 18 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.

## Conversion

- NIRx exports (.hdr + .wl1/.wl2) were written to SNIRF 1.1: channels are the S-D-Mask pairs in S-D-Key order, time = sample index / SamplingRate, events from the header marker table (or .evt file); durations are n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 72 of 72 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: NIRx export: events from hdr; positions (probeInfo.mat) not converted; NIRx hdr markers are start/end pairs of one code: one event per pair, duration = end - start.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (a) MNI / template 3D.

## Events

- 288 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- In every run the NIRStar header marker table holds 4 pairs of markers with the same trigger code (codes 1, 2, 4, 8, one pair each, in varying order); the NIRStar .evt file lists only the first of each pair. Each pair is written as one event: onset = first marker, duration = second - first (6.5-12.4 s).
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 1; 2; 4; 8.

## Known gaps

- no associated paper identified.
- the release states no paradigm and no associated paper was identified; the zip file is named GVS_fNIRS_scans.zip.


```
## sample sub-01/nirs/sub-01_task-unknown_run-1_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 3.90625,
  "NIRSChannelCount": 52,
  "NIRSSourceOptodeCount": 16,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 190.72,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH",
  "ManufacturersModelName": "NIRScout 16x24"
}

```
## sample sub-01/nirs/sub-01_task-unknown_run-1_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D8 760	NIRSCWAMPLITUDE	S1	D8	760.0	n/a	good
S1_D8 850	NIRSCWAMPLITUDE	S1	D8	850.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D3 850	NIRSCWAMPLITUDE	S2	D3	850.0	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	n/a	good
S3_D1 850	NIRSCWAMPLITUDE	S3	D1	850.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S4_D1 760	NIRSCWAMPLITUDE	S4	D1	760.0	n/a	good
S4_D1 850	NIRSCWAMPLITUDE	S4	D1	850.0	n/a	good
S4_D2 760	NIRSCWAMPLITUDE	S4	D2	760.0	n/a	good
S4_D2 850	NIRSCWAMPLITUDE	S4	D2	850.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	850.0	n/a	good
S5_D2 760	NIRSCWAMPLITUDE	S5	D2	760.0	n/a	good
S5_D2 850	NIRSCWAMPLITUDE	S5	D2	850.0	n/a	good
S6_D3 760	NIRSCWAMPLITUDE	S6	D3	760.0	n/a	good
S6_D3 850	NIRSCWAMPLITUDE	S6	D3	850.0	n/a	good
S7_D2 760	NIRSCWAMPLITUDE	S7	D2	760.0	n/a	good
S7_D2 850	NIRSCWAMPLITUDE	S7	D2	850.0	n/a	good
S7_D3 760	NIRSCWAMPLITUDE	S7	D3	760.0	n/a	good
S7_D3 850	NIRSCWAMPLITUDE	S7	D3	850.0	n/a	good
S8_D4 760	NIRSCWAMPLITUDE	S8	D4	760.0	n/a	good
S8_D4 850	NIRSCWAMPLITUDE	S8	D4	850.0	n/a	good
S8_D6 760	NIRSCWAMPLITUDE	S8	D6	760.0	n/a	good
S8_D6 850	NIRSCWAMPLITUDE	S8	D6	850.0	n/a	good
S9_D5 760	NIRSCWAMPLITUDE	S9	D5	
```
## sample sub-01/nirs/sub-01_task-unknown_run-1_events.tsv
```
onset	duration	trial_type	value
30.464	10.24	2	1.0
70.4	9.984	1	1.0
110.336	9.984	4	1.0
150.528	9.728	8	1.0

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
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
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
