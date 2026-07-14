# Third-Party Attribution

This project's post-processing, evaluation, and visualization code (in `src/`) is original work by Wonil La (Melo). It was developed and validated against outputs from the following third-party academic/open-source projects, which are **not vendored in this repository** — this repo only contains a small sample of their output data format for demonstration purposes.

| Reference | Link | License | Owner |
|---|---|---|---|
| TrackID3x3 (dataset + methodology reference) | https://github.com/open-starlab/TrackID3x3 | Apache License 2.0 | Kazuhiro Yamada, Keisuke Fujii, OpenSTARLab |
| CAMELTrack (upstream tracker, used to produce baseline MOT output) | https://github.com/TrackingLaboratory/CAMELTrack | Apache License 2.0 | TrackingLaboratory (VlSomers) |
| BoT-SORT (reference tracker, evaluated but not vendored here) | https://github.com/NirAharon/BoT-SORT | MIT License | Nir Aharon |

Citation for the underlying dataset:

Kazuhiro Yamada et al., "TrackID3x3: A Dataset and Algorithm for Multi-Player Tracking with Identification and Pose Estimation in 3x3 Basketball Full-court Videos."

**Note on commercial use:** The Apache 2.0 license on TrackID3x3/CAMELTrack permits commercial use, provided attribution is retained and any modifications are clearly noted. This is not legal advice — consult a lawyer before commercializing anything that directly incorporates or redistributes their code.
