# Dual Helmholtz resonator

SpectraSim against the **measured transmission loss**. Full description and charts: https://spectrasimulations.com/validation/dual-helmholtz-resonator/

**Key result:** 0.53 dB: median difference from the measured TL, 30 to 300 Hz

## Reference

Kim, H. (2011). Transmission loss of silencers with flow from a flow-impedance tube using burst signals. PhD dissertation, The Ohio State University (no DOI assigned). http://rave.ohiolink.edu/etdc/view?acc_num=osu1320338533

The reference data are not reproduced here; see the publication.

## Model

- Square duct 43 × 43 mm; first neck 40 mm in diameter and 85 mm long, first cavity 152.4 mm × 203.2 mm (diameter × length).
- Second neck 35 mm × 76.2 mm, second cavity 152.4 mm × 101.6 mm; 150 mm of duct on each side.
- Air at 20 °C (the thesis does not give the temperature of the test), no mean flow, anechoic ends.

## Result

- Nothing was fitted: geometry from the publication, SpectraSim’s default mesh, 1 Hz steps.
- Both resonances are slightly high in frequency, by 2.2 Hz and 1.2 Hz. Next to the steep first peak this shift alone gives the largest differences (up to 18.6 dB).
- The peaks are higher than measured because the model has no viscous or thermal losses.
- The measured points are read from the figure of the thesis: the open circles of the bitmap figure were located automatically; some overlapping circles are left out.

## Data in this folder

- `spectrasim-1.csv`: Dual Helmholtz resonator on a square duct. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
