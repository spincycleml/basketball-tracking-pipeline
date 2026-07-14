# Basketball Player Tracking Post-Processing Pipeline

**Author:** Wonil La (Melo)
**Origin:** Started as my DS 340W capstone project at Penn State University (with Zhenhang Sun); now maintained independently as the technical foundation for a Korean amateur basketball data platform.

## What this is

A post-processing and evaluation pipeline for multi-object tracking (MOT) outputs from 3x3 basketball games. Given raw tracker output (player/ball bounding boxes per frame), this pipeline:

1. **Cleans tracks** — smooths trajectories and filters out short, unreliable tracklets that raw trackers tend to produce in fast-paced, high-occlusion basketball footage.
2. **Evaluates tracking quality** — computes TI-HOTA (a temporally-informed HOTA variant) to compare baseline tracker output against the cleaned ("OURS") output.
3. **Visualizes results** — projects tracks onto a 2D court minimap and renders bounding boxes back onto video frames for qualitative review.

The pipeline is built to sit downstream of any MOT tracker (originally validated against [CAMELTrack](https://github.com/TrackingLaboratory/CAMELTrack) output on the [TrackID3x3](https://github.com/open-starlab/TrackID3x3) dataset), so it doesn't require re-running heavy detection/tracking models to reproduce results.

## Why it exists

I'm building this out as the core tracking engine behind a Korean amateur basketball analytics platform — the long-term goal is a mobile pipeline that turns uploaded game footage into automatic box scores and player attribute profiles. This repo is the research-grade starting point: the smoothing/filtering logic and evaluation harness that will get re-engineered into a production pipeline (YOLO11 + ByteTrack/BoT-SORT for tracking, TrackID3x3 as training data reference).

## Repository structure

```
├── src/
│   ├── postprocessing/     # Trajectory smoothing + short-track filtering (the core contribution)
│   ├── evaluation/         # TI-HOTA computation (Baseline vs. OURS)
│   ├── visualization/      # Court minimap projection, bbox rendering, color histograms
│   └── annotation_tools/   # Frame extraction, attribute tagging, heuristic labeling helpers
├── sample_data/
│   ├── ground_truth/       # 3 sample games, MOT format ground truth
│   ├── baseline_tracks/    # Same games, raw tracker (CAMELTrack) output
│   ├── ours_smoothed_tracks/  # Same games, after this pipeline's smoothing/filtering
│   └── court_images/       # Reference court images for homography
├── docs/
└── NOTICE.md               # Third-party attribution
```

> This repo intentionally ships a **small sample** (3 games) rather than the full dataset, to keep things lightweight. The full TrackID3x3 dataset is available from the [official project](https://github.com/open-starlab/TrackID3x3).

## Method summary

- **Input:** MOT-format text files (`frame_id, id, x, y, w, h, conf, cls, vis`) — one row per detected player/ball per frame.
- **Smoothing:** trajectory smoothing over each track's positional history to reduce jitter from detection noise.
- **Filtering:** short-lived tracklets (below a minimum length threshold) are dropped, since they're overwhelmingly identity-switch artifacts rather than real players entering/leaving frame.
- **Evaluation:** TI-HOTA scores baseline vs. cleaned tracks against ground truth, reported as summary statistics plus a scatter plot comparison.

Full methodology and results are in `src/postprocessing/smooth_mot_tracks.ipynb` and `src/evaluation/compute_TI-HOTA.ipynb`.

## Roadmap

- [ ] Replace notebook-based pipeline with a scriptable/CLI version
- [ ] Swap in a live tracker (YOLO11 + ByteTrack/BoT-SORT) instead of pre-computed MOT files
- [ ] Auto-generate box scores from cleaned tracks + court homography
- [ ] Player attribute profiling (NBA 2K-style archetype cards)

## Attribution

This project builds on published academic work and open-source tools. See [NOTICE.md](NOTICE.md) for full attribution and license details. In short: the base TrackID3x3/CAMELTrack code is Apache 2.0 licensed (commercial use permitted with attribution); this repo's own post-processing, evaluation, and visualization code is original work by the author.

## License

The author's original code in this repository (`src/`) is released under the MIT License — see [LICENSE](LICENSE). Third-party dependencies retain their original licenses; see [NOTICE.md](NOTICE.md).
