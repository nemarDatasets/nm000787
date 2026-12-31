[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000787-blue)](https://doi.org/10.82901/nemar.nm000787)

# fNIRS Scans: 18 participants in a galvanic vestibular stimulation study with sham, vibration and movement conditions (Montero 2023)

The original source files are not part of this NEMAR copy; the Figshare record is cited below.

In short: fNIRS recordings from a galvanic vestibular stimulation (GVS) paradigm with sham, vibration, and movement comparison conditions, four runs per participant (Montero 2023).

Repository copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

The dataset is provided in the native NIRStar format (.wl1 and .wl2 files) in Figshare release `10.6084/m9.figshare.22540213.v1`.

The Figshare release is linked to Hernández-Román et al. (2023, *European Journal of Neuroscience*), which describes a GVS fNIRS paradigm with sham, vibration, and movement comparison conditions: https://doi.org/10.1111/ejn.16041. The BIDS task label remains `unknown`, and filenames retain `task-unknown`; numeric event codes `1, 2, 4, 8` are preserved exactly as recorded without guessing a code-to-condition mapping.


## Citation and contact

Montero, Samuel (2023). "fNIRS Scans". Figshare, https://doi.org/10.6084/m9.figshare.22540213.v1 (CC-BY-4.0); related study: Hernández-Román et al. (2023), Eur. J. Neurosci., https://doi.org/10.1111/ejn.16041. This deposit is a converted from upstream recordings BIDS conversion of that release.

## Source

- Repository: figshare (figshare:22540213)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.22540213.v1
- URL: https://figshare.com/articles/dataset/fNIRS_Scans/22540213
- Creators (repository metadata): Montero, Samuel
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0, matching Figshare v1 record 10.6084/m9.figshare.22540213.v1 (CC-BY-4.0).
- Ethics approvals recorded in dataset_description.json: Ethical committee of the Faculty of Medicine at the Universidad Autónoma de Puebla (SIEP/C. I/2019/319), verified in Hernández-Román et al. (2023), Eur. J. Neurosci., https://doi.org/10.1111/ejn.16041.


## At a glance

- 18 participants; 72 SNIRF recordings (4 runs per participant); task: unknown; 52 channels per recording, all `NIRSCWAMPLITUDE`; device: NIRx Medizintechnik GmbH NIRScout 16x24; sampling: exactly 3.90625 Hz.

## Contents of this copy

- Recordings converted: 72 of 72 selected (nirx files in the release); subjects: 18; total duration: 3.812 h.
- fNIRS recording files found by the census, by format: {'nirx': 72}. Only the nirx files were converted.
- Per run, the NIRx probeInfo.mat (NIRStar template-head optode positions), nirsInfo.mat, NIRSlab exportData text files (oxy-, deoxy-, total Hb and O2sat), Detectors and Conditions folders (including a second .evt copy) and further acquisition and configuration files are not converted; they stay available from the source.
- Tasks (BIDS task labels): unknown.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files: 72 `*_channels.tsv` files, each with 52 `NIRSCWAMPLITUDE` rows (3,744 rows total); channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 18 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.

## Conversion

- NIRx exports (.hdr + .wl1/.wl2) were written to SNIRF 1.1: channels are the S-D-Mask pairs in S-D-Key order, time = sample index / SamplingRate, events from the header marker table (or .evt file); durations are computed from start/end marker pairs (6.5-12.4 s).
- Subject labels are plain numeric codes.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: NIRx export: events from hdr; positions taken from probeInfo.mat (see Optode positions); NIRx hdr markers are start/end pairs of one code: one event per pair, duration = end - start.

## Optode positions

- The recording files now carry 3D optode positions (SNIRF probe/sourcePos3D and detectorPos3D, millimetres) and optodes.tsv lists the same coordinates.
- Source: the NIRStar `*_probeInfo.mat` files of the release (figshare:22540213; NIRStar *_probeInfo.mat files; fields probeInfo.probes.coords_s3 and coords_d3; the files do not name the head model). All 76 probeInfo files of the release hold the same optode coordinates (16 sources, 8 detectors), so one layout is used for every recording.
- These are template positions of the cap layout on a standard head model written by the acquisition software, in millimetres (converted from the centimetre values of probeInfo.mat). They are not participant-specific measurements: no optode position was digitised or measured on any participant, and every recording carries the same template layout. The probeInfo files carry no unit field; centimetres is the convention of this NIRx format (as read by MNE-Python's NIRx reader) and the only reading under which the distances match the nominal values of the NIRStar headers. coordsystem.json says Other because the files do not state the exact template variant or coordinate frame.
- Source-detector distances computed from these positions: 27.0-46.4 mm for the regular channels (the NIRStar headers give nominal 30 mm).
- The 2D layout coordinates of probeInfo (coords_s2/coords_d2, unitless drawing coordinates) are not converted.

## Events

- 288 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- In every run the NIRStar header marker table holds 4 pairs of markers with the same trigger code (codes 1, 2, 4, 8, one pair each, in varying order); the NIRStar .evt file lists only the first of each pair. Each pair is written as one event: onset = first marker, duration = second - first (6.5-12.4 s).
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 1; 2; 4; 8.
- Codes `1, 2, 4, 8` are preserved as recorded; this copy does not infer which numeric code corresponds to sham, vibration, movement, or GVS.

## Directory layout

```text
dataset_description.json  README  CHANGES  LICENSE
participants.tsv          participants.json
sub-*/nirs/               72 BIDS-NIRS JSON/TSV/SNIRF recording sets
code/                     conversion, processing, QC, and review code
derivatives/neuralreport/ generated report derivative
```

## Ethics

- Approval: Ethical committee of the Faculty of Medicine at the Universidad Autónoma de Puebla (SIEP/C. I/2019/319), verified in Hernández-Román et al. (2023), Eur. J. Neurosci. (https://doi.org/10.1111/ejn.16041 AAM).

## Source data, code and quality checks (version 1.0.1)

- code/: the conversion code and inputs used for this copy, conversion and curation scripts, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 21 outlier recordings.

## Paper and verification

- Repository record: Montero, Samuel (first author) (2023). fNIRS Scans. https://doi.org/10.6084/m9.figshare.22540213.v1
- Association with this dataset: Figshare `10.6084/m9.figshare.22540213.v1` is linked to Hernández-Román et al. (2023, *Eur. J. Neurosci.*), https://doi.org/10.1111/ejn.16041, which describes the GVS fNIRS paradigm and its sham, vibration, and movement comparison conditions. The task label remains unknown in this deposit; event codes `1, 2, 4, 8` are preserved without a guessed code-to-condition mapping.
- Agrees (0): none of the checked facts.
- Filled in from the repository record (0): no BIDS metadata field.
- Disagrees (0): nothing.
## SNIRF container notes
- All 72 SNIRF files in the current HEAD were verified directly: all 72 carry non-NaN 3D standard-head template optode coordinates (`sourcePos3D` shape 16x3, `detectorPos3D` shape 8x3, `LengthUnit` = `mm`, matching `optodes.tsv`; not participant-specific digitised measurements). All 72 open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are unchanged.
