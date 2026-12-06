# EEG Dataset of Exploring Navigation in Virtual Reality

## Overview

Wireless `500 Hz` `32`-channel scalp electroencephalography (`EEG`, `mBrainTrain Smarting PRO` amplifier via `mbt Smarting Streamer` in BrainVision `.vhdr`/`.eeg`/`.vmrk` format with individual `CapTrak` 3D digitized electrode coordinates), `1,000 Hz` virtual-reality (`VR`) spatial/social navigation trajectory and behavioral recall logs (`beh/`), and standardized psychological questionnaire phenotypes (`phenotype/`) recorded from `60` healthy right-handed adults (`30` female, `30` male; ages `18–36` years, mean `22.6` years; `59` participants with `241` BrainVision EEG runs (`sub-16` contains behavioral trajectory and questionnaire tables only, as EEG could not be recorded due to equipment malfunction documented in Zheng et al., 2025, Methods — Participants)) navigating a Unity 3D `HTC Vive Pro` environment with spatial landmarks, reward/punishment treasure boxes, and social avatars, curated from version-pinned Science Data Bank (`ScienceDB`) `V3` (`doi:10.57760/sciencedb.23155`, `CC0-1.0`; Junyuan Zheng, Xuanji Chen, & Haiyan Wu, *Scientific Data*, 2025, `10.1038/s41597-025-06175-2`).

## Cohort, Upstream ScienceDB V3 Inventory, and De-identification

- **Participant coverage (`60` enrolled participants; `59` with EEG)**: All `60` participants (`sub-01`–`sub-60`) from upstream `An EEG Dataset of Exploring Navigation in Virtual Reality.zip` (`V3`) are preserved. Per Zheng et al. (2025), `sub-16` completed behavioral navigation and psychometric questionnaires while EEG acquisition failed due to equipment malfunction; `sub-01`–`sub-08` and `sub-10` completed the 8-box/8-avatar (`HARD`) map configuration while `sub-09` and `sub-11`–`sub-60` completed the 4-box/4-avatar (`EASY`) configuration; and `sub-48`–`sub-60` were recorded with Smarting Streamer online Artifact Subspace Reconstruction (`ASR`) active during acquisition (disclosed in `*_eeg.json` `HardwareFilters`), whereas `sub-01`–`sub-47` are unfiltered raw recordings.
- **Deduplicated primary BrainVision signal tree & full behavioral de-identification**: Upstream included duplicate `.fif` exports alongside BrainVision triplets inside `sub-*/eeg/` plus preprocessed epoch files in `derivatives/epochs/*.fif`. Only the primary BrainVision signal triplets, CapTrak 3D sensor coordinates, `beh/` tables, and `phenotype/` tables are retained here so every signal file passes binary identifier screening (`screen --committed: clean`) without `.fif` duplication. Calendar dates and PsychoPy session aliases in `beh/*_beh.tsv` (`date` columns set to `n/a`, `navtrajectory` clock timestamps converted to elapsed seconds from session start, and `participant_id` normalized to `sub-01`–`sub-60`), `*_scans.tsv` `acq_time`, and BrainVision headers were scrubbed, and `*_eeg.json` `Manufacturer` was corrected from MNE-BIDS's default `"Brain Products"` to `"mBrainTrain"` (`"Smarting PRO"`, `50 Hz` University of Macau mains).
- **Authors note**: `dataset_description.json` `Authors` matches the ScienceDB V3 DataCite creator metadata (`["Haiyan Wu", "Xuanji Chen", "Junyuan Zheng"]`; companion *Scientific Data* 2025 article order: Junyuan Zheng, Xuanji Chen, and Haiyan Wu).

## Paradigm and LSL Trigger Key (`trigger_information.csv` & `Trigger.md`)

- **VR Spatial & Social Navigation (`task-navigation`, `236` event files, `75400` total events)**:
  - `Stage 0` (Resting State): `20` = `60 s` eyes-open resting-state baseline onset.
  - `Stage 1` (Practice & Surprise Memory Test): `21–34` = Unity practice lap onset markers; `40` = directional ground-arrow contact; `50` = PsychoPy Surprise Memory Test stimulus onset; `51, 52` = memory sequence submission markers.
  - `Stage 2` (Spatial & Social Wayfinding): `54–90` = navigation/recall trial onset markers (`6` blocks × `6` trials); `91–96` = landmark pointing instructions across 6 landmarks; `101–108` = spatial treasure-box interactions (`101, 102, 105, 107` coin reward; `103, 104, 106, 108` bomb punishment); `111–118` = social avatar interactions (`111, 113, 115, 116` smiling greeting reward; `112, 114, 117, 118` indifferent sigh punishment); `139` = anxiety rating (`1–7`); `140` = willingness-to-explore rating (`1–7`); `142` = target landmark contact.
  - `Stage 3` (Post-Navigation Recognition & Scene Arrangement): `151–204` = PsychoPy object recognition and spatial scene-arrangement LSL markers (sample counts: `100` (`1`), `101` (`585`), `102` (`404`), `103` (`173`), `104` (`176`), `105` (`432`), `106` (`110`), `107` (`277`), `108` (`108`), `109` (`1`), `110` (`1`), `111` (`561`), `112` (`98`), `113` (`366`), `114` (`89`), `115` (`442`), `116` (`105`), `117` (`543`), `118` (`160`), `139` (`1746`), `140` (`1647`), `142` (`2162`), `151` (`3615`), `152` (`4202`), `153` (`6102`)).

## Ethics and Provenance

- **Ethics Approval** (`10.1038/s41597-025-06175-2`, Methods — Participants): "Each participant voluntarily enrolled in and signed the informed consent form before the experiment and received a 200-mops supermarket coupon as compensation for their participation. All the procedures involved were by the Declaration of Helsinki and were approved by the Institutional Review Board (IRB) of the University of Macau (BSERE21-APP005-ICI)."
- **Source Dataset (version-pinned ScienceDB V3)**: https://www.scidb.cn/en/detail?dataSetId=9cacad83bdaa45d08a264c7f2d21a222&version=V3 (`10.57760/sciencedb.23155`, Version `V3`, `CC0-1.0`)
- **Companion Publication**: https://doi.org/10.1038/s41597-025-06175-2

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

