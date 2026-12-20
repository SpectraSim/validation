# Long perforated-tube silencer

SpectraSim against the **measured transmission loss**. Full description and charts: https://spectrasimulations.com/validation/perforated-tube-silencer-long/

**Key result:** 0.79 dB: rms difference from the measured TL; all points read within ±3 dB

## Reference

Kim, H. (2011). Transmission loss of silencers with flow from a flow-impedance tube using burst signals. PhD dissertation, The Ohio State University (no DOI assigned). http://rave.ohiolink.edu/etdc/view?acc_num=osu1320338533

The reference data are not reproduced here; see the publication.

## Model

- Tube 49 mm in diameter through a chamber of 102 mm in diameter and 257 mm long; wall 0.8 mm.
- Holes 2.49 mm in diameter, 2.0 % open area.
- Perforate impedance: the model of Elnady and Åbom, SpectraSim’s default for a through-flow perforated tube.
- Air at 20 °C (the thesis does not give the temperature of the test), no mean flow, anechoic ends.

## Result

- Nothing was fitted: geometry from the publication, SpectraSim’s default mesh. The perforate model was chosen before the first run.
- The measured points are read from the figure of the thesis: the open circles of the bitmap figure were located automatically; a few hidden by other symbols are left out.

## Data in this folder

- `spectrasim-1.csv`: Long perforated-tube silencer, 2.0 % open area. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
