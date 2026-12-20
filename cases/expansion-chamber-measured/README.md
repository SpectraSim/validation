# Expansion chamber against measurement

SpectraSim against the **measured transmission loss**. Full description and charts: https://spectrasimulations.com/validation/expansion-chamber-measured/

**Key result:** 1.4 dB: median difference from the measured TL, 30 to 3200 Hz

## Reference

Kim, H. (2011). Transmission loss of silencers with flow from a flow-impedance tube using burst signals. PhD dissertation, The Ohio State University (no DOI assigned). http://rave.ohiolink.edu/etdc/view?acc_num=osu1320338533

The reference data are not reproduced here; see the publication.

## Model

- Pipes 49 mm in diameter; chamber 153 mm in diameter and 540 mm long; pipes 100 mm long in the model.
- Air at 20 °C (the thesis does not give the temperature of the test), no mean flow, anechoic ends.
- 319 frequencies in 10 Hz steps.

## Result

- Nothing was fitted: geometry from the publication, SpectraSim’s default mesh.
- This case is partly within the ±3 dB criterion: the rms difference is below 3 dB, but 85 % of the points, not 90 %, are within ±3 dB.
- Above about 2.5 kHz the field in the chamber is no longer plane. The measured domes end there in a peak followed by a low plateau; SpectraSim reproduces both, with a 19 Hz shift of the peak.
- The largest differences sit on the steep sides of the domes and of that peak, where a small shift in frequency is many decibels. Up to 2.5 kHz the rms difference is 1.7 dB, above it 4.8 dB.
- The measured points are read from the figure of the thesis: their plotted coordinates were read from the vector drawing.

## Data in this folder

- `spectrasim-1.csv`: Expansion chamber, 49 / 153 mm, 540 mm long. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
