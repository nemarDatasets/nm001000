[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001000-blue)](https://doi.org/10.82901/nemar.nm001000)

# Data for Handwriting Imagery(LTVA&HTVA)

NEMAR BIDS-NIRS copy of a public data release (Mendeley Data st526bwmkc), converted to SNIRF. Please cite the original release and paper.

## Dataset type: derivative

- The release holds hemoglobin concentration tables (HbO, HbR, HbT), not raw intensities.
- dataset_description.json therefore says DatasetType "derivative".

## Processing applied before release (as described by the source)

- The release does not describe how the concentrations were computed or whether they were filtered. The associated paper says only: "EEG and fNIRS data were collected and preprocessed".
- Device, from the paper: "The device of fNIRS acquisition is a portable 16 channel (China Danyang Huichuang Nir Smart) with a sampling frequency of 20Hz". The sampling frequency of each recording here is read from the Parameter sheet of its workbook (20, 25 or 50 Hz), which does not always equal the paper's 20 Hz.


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the upstream Mendeley Data record doi:10.17632/st526bwmkc.1, Creative Commons Attribution 4.0 International).
- Ethics approvals recorded in dataset_description.json: All participants had no history of mental illness, provided informed consent, and the study received approval from the Medical Ethics Committee of Kunming University of Science and Technology. (Ding et al., preprint of doi:10.1007/s11571-025-10274-6, Research Square rs-5350539, section II.A).


## At a glance

- 5 participant(s); 8 SNIRF recording(s); task(s): handwriting, rest; sampling 20, 25, and 50 Hz (three recordings at 20 Hz, four at 25 Hz, and one at 50 Hz); channels: four recordings with 33 channels (HbO/HbR/HbT source-detector pairs), four with 9 channels (conversion is signal-identical; details in Conversion below).

## Contents of this copy

- 8 recordings from 8 of the release's concentration workbooks (a ninth workbook is an exact duplicate of another and is left out), from about 2 to 40 minutes.
- Grouping into 5 participants and sessions was done by the converter from the letter codes in the source file names (for example two workbooks with the same code are two sessions of one participant). The release has no participant table, so this grouping is an inference and is not confirmed by the source. The source file names are not reproduced here because they look like participant initials.
- Task labels `handwriting` and `rest` were chosen by the converter (`rest` for the workbook whose name carries the extra letters 'rs'); the release does not label the recordings. events.tsv holds the marker columns of the workbooks.
- Not included: the EEG .mat files, the questionnaire (scale) spreadsheets and the online-test files of the Mendeley record.

## Channels, optodes and units

- Source-detector pairs (S<i>-D<j>) are the column headers of the release workbooks. HbT columns are typed MISC (BIDS has no type for total hemoglobin).
- optodes.tsv coordinates are n/a; the paper shows the layout only as a figure.
- Units: not stated by the release; channels.tsv units are n/a.


## Citation and contact

Peng Ding. "Data for Handwriting Imagery(LTVA&HTVA)". https://data.mendeley.com/datasets/st526bwmkc/1. This deposit is a signal-identical BIDS conversion of that release.

## Source and licence

- Repository: Mendeley Data, https://data.mendeley.com/datasets/st526bwmkc/1 (doi:10.17632/st526bwmkc.1), "Data for Handwriting Imagery(LTVA&HTVA)", contributor Peng Ding
- Licence stated by Mendeley Data: CC BY 4.0
- Associated paper (not linked in the Mendeley record; matched by author, title terms LTVA/HTVA and content): Ding P, et al. HWI encoding/decoding of a non-invasive HWI-BCI paradigm based on temporal variation abundance scale. Cogn Neurodyn. doi:10.1007/s11571-025-10274-6

## Ethics

- "All participants had no history of mental illness, provided informed consent, and the study received approval from the Medical Ethics Committee of Kunming University of Science and Technology." (preprint of the paper, Research Square rs-5350539)

## Not stated by the source / not in the release

- Participant table, task labels per recording, optode coordinates, units and processing steps.

## Conversion

- Workbook columns were written to SNIRF as processed HbO/HbR/HbT (dataType 99999); values are unchanged.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. HbT is in a second data block of the same file (`/nirs/data2`) with the same time vector, because MNE-Python has no channel type for it and reads `/nirs/data1` only. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 8 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
