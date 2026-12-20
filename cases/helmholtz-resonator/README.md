# Helmholtz resonator against measurement

SpectraSim against the **measured transmission loss**. Full description and charts: https://spectrasimulations.com/validation/helmholtz-resonator/

**Key result:** 0.21 dB: median difference from the measured TL, 50 to 203 Hz

## Reference

Kim, H. (2011). Transmission loss of silencers with flow from a flow-impedance tube using burst signals. PhD dissertation, The Ohio State University (no DOI assigned). http://rave.ohiolink.edu/etdc/view?acc_num=osu1320338533

The reference data are not reproduced here; see the publication.

## Model

- Duct 49 mm in diameter; neck 40.44 mm in diameter and 85 mm long; cavity 153.2 mm in diameter and 244.2 mm long.
- The neck length is taken from the crown of the duct, as the thesis draws it; 150 mm of duct on each side.
- Air at 20 °C (the thesis does not give the temperature of the test), no mean flow, anechoic ends.

## Result

- Nothing was fitted: geometry from the publication, SpectraSim’s default mesh, 1 Hz steps.
- The reactance is worked out from the computed scattering matrix of the same run, with the side-branch equation of the thesis. The ±3 dB criterion does not apply to it. The resistance is not compared, because the model has no losses.
- The height of the peak is not predicted: the model has no viscous or thermal losses in the neck, so its resonance is sharper than the real one. This is where the largest difference (12.6 dB) occurs.
- The measured points are read from the figure of the thesis: their plotted coordinates were read from the vector drawing.

## Data in this folder

- `spectrasim-1.csv`: Helmholtz resonator on a 49 mm duct. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
- `spectrasim-2.csv`: Helmholtz resonator: reactance at the neck. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Reactance ÷ ρc (1/m²).
