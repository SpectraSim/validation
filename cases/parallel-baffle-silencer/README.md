# Parallel-baffle (splitter) silencer

SpectraSim against the **measured transmission loss (Mechel, Formulas of Acoustics, J.22)**. Full description and charts: https://spectrasimulations.com/validation/parallel-baffle-silencer/

**Key result:** 1.37 dB: TL rms difference, 50 Hz to 4 kHz

## Reference

Mechel, F. P. (ed.) (2008). Formulas of Acoustics. 2nd edition, Springer, Berlin, Heidelberg, section J.22. https://doi.org/10.1007/978-3-540-76833-3

The reference data are not reproduced here; see the publication.

## Model

- Silencer length 0.5 m, airway 0.24 m, splitter 0.36 m; mineral fibre 11 kPa·s/m², hard splitter heads.
- Porous foil cover as a purely resistive screen of one ρc; its mass is neglected, which matters only below about 300 Hz.
- One periodic cell (half a splitter and half an airway) with rigid symmetry walls, plane-wave incidence, 91 frequencies from 40 Hz to 4 kHz.

## Result

- Every 1/3-octave band from 100 Hz to 4 kHz is within the ±3 dB acceptance criterion.
- The 630 Hz peak is reproduced: it sits at the first cross-mode cut-on of the 0.6 m splitter period.
- Without the foil the rms is about the same, but the TL is 2–3 dB too high from 500 Hz to 1.25 kHz: the foil is needed to match the measurement.

## Data in this folder

- `spectrasim-1.csv`: Parallel-baffle silencer (Mechel 2008, J.22). Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
