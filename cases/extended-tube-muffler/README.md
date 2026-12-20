# Muffler with an extended-tube chamber

SpectraSim against the **the same model in a commercial finite-element code**. Full description and charts: https://spectrasimulations.com/validation/extended-tube-muffler/

**Key result:** 0.12 dB: TL rms difference, 20 Hz to 1 kHz

## Reference

Not a publication: see the case page.

The reference data are not reproduced here; see the publication.

## Model

- Chamber 85.4 mm in diameter and 200 mm long; tubes of 25 mm reaching 100 mm (inlet) and 50 mm (outlet) into it.
- The tube walls inside the chamber are rigid walls of zero thickness.
- Air at 20 °C, anechoic ends, 197 frequencies in 5 Hz steps; SpectraSim’s default mesh.

## Result

- Both programs solve the same model: this shows that SpectraSim solves the equations as a commercial finite-element code does, not that the model describes a real muffler.
- The quarter-wave resonance of the extended tubes lands at the same frequency in both.

## Data in this folder

- `spectrasim-1.csv`: Muffler with an extended-tube chamber, 20 °C. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
