# Breakout noise of sheet-metal ducts

SpectraSim against the **measured breakout transmission loss**. Full description and charts: https://spectrasimulations.com/validation/duct-breakout-noise/

**Key result:** 1.2 dB: rms difference, 30 × 60 cm duct, 500–4000 Hz; 2.4 dB from 50 to 400 Hz

## Reference

Li, C. (2024). Propagation of vibro-acoustic energy in ducts: measurement, simulation, and attenuation studies. PhD dissertation, University of Kentucky. https://doi.org/10.13023/etd.2024.255

The reference data are not reproduced here; see the publication.

## Model

- Status: the breakout calculation is part of the Vibro-Acoustics module, released with SpectraSim Beta 1.5. These runs use its solver, started from validation scripts.
- Unlined galvanised-steel ducts, 5.79 m long: 30 × 60 cm with a 0.70 mm wall and 30 × 30 cm with a 0.85 mm wall (from the gauge number).
- The walls are a vibrating shell, solved together with the sound inside; boundary elements give the sound power radiated outside. A quarter of the duct is modelled with symmetry planes.
- 50–400 Hz: the full length, a plane wave, port rims fixed and four transverse joints with pinned panel edges.
- 500–4000 Hz: 1.2 m of the duct, rims fixed, every duct mode that can propagate, with equal modal energy density and no phase relation.
- Assumed, not measured: wall loss factor 0.01, and the number and stiffness of the joints. Nothing was fitted.
- Breakout transmission loss = 10 lg (incident power / radiated power) + 10 lg (wall surface / cross-section).

## Result

- 30 × 60 cm: every band from 500 to 4000 Hz is within 2.1 dB (rms 1.2 dB). Over all 20 bands the rms is 1.9 dB and 90 % are within ±3 dB, so the case is within the criterion.
- 30 × 30 cm: rms 1.9 dB from 500 Hz, with one band outside, 5.5 dB too low at 630 Hz. Around 80–125 Hz the model is 6 to 8 dB too low. Over all 20 bands the rms is 3.3 dB: outside the criterion.
- The measurement shows a weaker dip near the first wall resonance than the model does. The assumed damping and joints are the likely reason; this has not been proven.
- Three more ducts of the series (30 × 91, 60 × 60 and 60 × 91 cm) were solved with the full length up to 400 Hz only: rms 2.5, 2.7 and 1.6 dB.
- For the circular duct with a 10 mm wall, the agreement with the published model ends at 1550 Hz: between 1600 and 1950 Hz the difference is up to 8 dB. It is not explained and is not counted as validated.

## Data in this folder

- `spectrasim-1.csv`: Breakout of a 30 × 60 cm sheet-metal duct. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Breakout transmission loss (dB).
- `spectrasim-2.csv`: Breakout of a 30 × 30 cm sheet-metal duct. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Breakout transmission loss (dB).
- `spectrasim-3.csv`: Circular steel duct, 1 m diameter, 1 mm wall. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Breakout transmission loss (dB).
