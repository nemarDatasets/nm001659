[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001659-blue)](https://doi.org/10.82901/nemar.nm001659)

# Analysis data and code for “Walking-only calibration of typical stair electromyography envelopes: incremental value of residual transfer beyond gain calibration” (raw EMG trial only; analysis code not included)

This BIDS-EMG dataset contains the one raw, unfiltered numerical surface-EMG excerpt included in the secondary analysis package, not the package's processed phase-normalized envelopes or frozen model outputs.

Source and scope
================
The exact converted registry release is Figshare version 1, https://doi.org/10.6084/m9.figshare.34886214.v1 (CC BY 4.0). Its registry title and sole registry creator, Lei Liu, are preserved. The included file `example_raw_trial/S001_first_walking_trial.mat` is a real, anonymized excerpt derived from the underlying Gait120 version 1 release, https://doi.org/10.6084/m9.figshare.27677016.v1 (CC BY 4.0). It contains one LevelWalking Trial01 recording from public pseudonym S001: 5,540 samples, 12 right-leg EMG channels, 2,000 Hz, and values documented in volts. All 5,540 × 12 values were converted to a 24-bit BDF microvolt header scale without filtering or resampling.

The secondary source release includes one raw S001 walking-trial excerpt from the 120-person Gait120 cohort; processed phase-normalized envelopes for the remaining cohort are omitted because they lack physical time.

The archive's 101-point phase-normalized LP/RMS envelopes, predictions, models, allocations, scores, figures, PDFs, participant tables, code, and other analysis artifacts were omitted. They are either model/statistical outputs, unscreenable documents, or phase-normalized waveforms without an absolute time base. The complete package remains available at the pinned DOI.

Labels and events
=================
The task label `levelwalking` maps directly to the source label `LevelWalking`. The BDF channels retain all twelve source muscle names. Two event intervals were converted from the supplied 100 Hz marker-frame coordinates. Because their semantic meaning is not documented in the secondary package, they are labeled `source_gait_event` without an invented interpretation.

Ethics
======
The Gait120 paper states exactly: "This study was approved by the Institutional Review Board (IRB No. KH2023-053) at Korea Advanced Institute of Science and Technology (KAIST) to conduct the study and publicly share the anonymized data. Written informed consent was obtained from all participants prior to their participation in the experiment."

License and citation
====================
The secondary package and underlying Gait120 source material both state CC BY 4.0. Cite the versioned secondary release 10.6084/m9.figshare.34886214.v1, the underlying dataset 10.6084/m9.figshare.27677016.v1, and the Gait120 article https://doi.org/10.1038/s41597-025-05391-0.
