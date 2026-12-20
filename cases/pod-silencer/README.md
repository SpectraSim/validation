# Pod silencer with absorbing pod and lining

SpectraSim against the **the paper’s own plane-wave theory (Munjal, 2003), solved again with the same inputs**. Full description and charts: https://spectrasimulations.com/validation/pod-silencer/

**Key result:** 1.3 dB: TL rms difference below the 1.7 kHz cut-on

## Reference

Munjal, M. L. (2003). Analysis and design of pod silencers. Journal of Sound and Vibration, 262(3), 497–507. https://doi.org/10.1016/S0022-460X(03)00108-1

The reference data are not reproduced here; see the publication.

## Model

- Pod radius 50 mm, flow passage to 100 mm, lining to 150 mm, 500 mm long; cones of 150 mm to pipes of 50 mm radius.
- Pod and lining: 15 kPa·s/m² packing with Mechel’s Delany–Bazley constants, entered as user constants; no protective perforate (the paper gives none).
- Air at 24.6 °C; a 30° sector with symmetry planes, exact for plane-wave excitation; 229 frequencies from 20 Hz to 5 kHz.

## Result

- The reference is the paper’s own bulk-reacting plane-wave theory, solved again with the same inputs, so both sides use exactly the same data.
- Full silencer at low frequency: the 80 Hz peak (9.3 against 9.5 dB), the 150 Hz dip and the 250 Hz shoulder are reproduced.
- Above about 1.2 kHz the paper’s printed curve lies 7–13 dB below both SpectraSim and the re-solved theory: the gap is in the paper’s inputs, most likely an unreported protective perforate. Its figure is a check below 1 kHz only.

## Data in this folder

- `spectrasim-1.csv`: Pod silencer (Munjal 2003): absorbing section alone. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
- `spectrasim-2.csv`: Pod silencer (Munjal 2003): full silencer with cones. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
