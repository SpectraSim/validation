# Expansion chamber against the exact 1-D solution

SpectraSim against the **exact one-dimensional solutions**. Full description and charts: https://spectrasimulations.com/validation/expansion-chamber/

**Key result:** 0.38 dB: below 0.4 of the first cross-mode cut-on

## Reference

Not a publication: see the case page.

The reference data are not reproduced here; see the publication.

## Model

- Pipes of 30 mm, chamber of 90 mm and 500 mm long: an area ratio of 9.
- Air at 20 °C, anechoic ends, 146 frequencies from 50 Hz to 1.5 kHz.
- A straight duct is checked the same way: its transmission coefficient comes out exactly 1.

## Result

- The 1-D solution is exact only for plane waves. Towards the chamber’s first cross-mode (2235 Hz) the real 3-D field departs from it, so the small differences above 0.4 of that cut-on are the limit of the theory, not of the solver.

## Data in this folder

- `spectrasim-1.csv`: Expansion chamber D1 = 30 mm, D2 = 90 mm, L = 500 mm, 20 °C. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
