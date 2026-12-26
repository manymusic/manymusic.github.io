---
title: Regressing EXG out
layout: page
parent: ManyMusic-Rec
nav_order: 3
---
# Regressing EXG out from EEG
Updated: 2025-12-29

## Do we see temporal gamma from T7/T8 or just muscle artefacts?

Because of the proximity to the EEG electrodes, the frontalis and temporalis muscles generate strong electromyographic (EMG) artefacts in EEG recordings. 
Their spectral and topographical characteristics in EEG recordings are well-documented in [Goncharova+.2003] (see their Fig. 6).

Based on [Goncharova+.2003], our dataset seems to show typical *"frontalis artefacts"* in the lower frequency band (0.5-30 Hz) and *"temporalis artefacts"* in the higher frequency band (30-50 Hz).

In addition, our dataset also shows the temporal electrodes (T7 and T8) with strong power in the higher (30-50 Hz) band.
This is consistent with the "muscle activity topography" in Fig. 3 of [Ma+.2012], where the CO2-induced gamma band (24-50 Hz) power in the T7 and T8 channels was significantly reduced by their ICA-based EMG denoising algorithm.

Therefore, we attempted to regress out the EXG channels (vertical and horizontal electrooculography \[EOGv, EOGh\], smiling and frowning EMGs \[EMGs, EMGf\], and X-/Y-/Z-accelerometer \[ACC_X, ACC_Y, ACC_Z\]) from the EEG channels by using a general linear model:
<!-- $$\mathbf{y}^{[i]} = \mathbf{X}\mathbf{b}^{[i]} + \mathbf{e}^{[i]}$$
where $\mathbf{y}^{[i]}$ is the timeseries of the $i$-th EEG channel, $\mathbf{b}^{[i]}$ is the coefficient vector, $\mathbf{X}$ is a matrix of the EXG channels including an intercept, and $\mathbf{e}^{[i]}$ is the residual timeseries. -->

**Y** = **X** **B** + **E**

where **Y** is a matrix of the EEG channels' timeseries, **B** is a coefficient matrix, **X** is a matrix of the EXG channels including an intercept, and **E** is a matrix of the residuals.
The residuals were then used as the *"denoised"* EEG signals.


---
[Goncharova+.2003]: https://doi.org/10.1016/S1388-2457(03)00093-2
[Ma+.2012]: https://doi.org/10.1016/j.clinph.2011.11.083
