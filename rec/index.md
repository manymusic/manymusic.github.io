---
title: ManyMusic-Rec
layout: page
nav_order: 2
has_children: true
---

# ManyMusic-Rec: EEG+ data

The EEG+ data acquisition of the [ManyMusic](/) project was carried out from December 2025 to May 2026 at the Max Planck Institute for Empirical Aesthetics.
Please direct any questions to [Dr. Seung-Goo Kim](mailto:seung-goo.kim@ae.mpg.de).

**Status:** completed ✅

## What was recorded

- **EEG**: 32 channels in the International 10-20 System
- **EXG**: vertical and horizontal EOG, facial EMG (smiling and frowning), acceleration (X/Y/Z), skin conductance, respiration and pulse
- **Ratings**: continuous ratings with a trackball and a horizontal slider, and overall ratings of emotional responses
- **Resting-state EEG**: with eyes open and eyes closed

See [Technical details](tech-details.html) for the equipment and [Repair notes](repairs.html) for what went wrong and how it was fixed.

## How the channels were checked

- *EEG*: "BAD" channels were identified by EEGLAB/CLEAN_ARTIFACTS().
- *EXG*: "BAD" channels were identified by value ranges (and expected peak frequencies for RESP & PULSE).

<!-- FIGURE: percentages of "GOOD" runs for each channel -->
<!-- FIGURE: overall emotional responses, pooled -->
