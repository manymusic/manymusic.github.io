---
title: Quality control
layout: page
parent: ManyMusic-Acq
nav_order: 1
---

# Quality control

## Head motion
Framewise displacement (FD) was computed for the music and the resting runs, and summarised by its maximum, median and standard deviation (mm). Runs with major issues (e.g., a wrong song was played or a wrong MR sequence was used) were to be rerun. Head motion > 1 mm or a flatlined EyeLink counted as minor issues.

<!-- FIGURE: framewise displacement -->

## Unwarping warped
The EPI data were unwarped using `topup`.

<!-- FIGURE: unwarping -->

## Principal and independent components
Principal components (PCA) and independent components (ICA) were computed for the runs, and independent components also for the resting runs (FSL's MELODIC).

<!-- FIGURE: component maps -->

## ICA kitchen
Leaking components := ICA-AROMA classified as NON-NOISE but with the ZEBRA pattern, which are highly indicative of slice leakage artefacts from the multi-band slice-confusion. See [Slice leakage](repairs.html#slice-leakage-) for the whole story. 🦓

<!-- FIGURE: number of leaking components -->
