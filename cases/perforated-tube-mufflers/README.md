# Four perforated-tube mufflers

SpectraSim against the **measured transmission loss**. Full description and charts: https://spectrasimulations.com/validation/perforated-tube-mufflers/

**Key result:** 1.5 to 2.7 dB: rms difference over the four mufflers; one within the ±3 dB criterion, three partly

## Reference

Zuo, S., Wei, K. and Wu, X. (2016). Multi-objective optimization of a multi-chamber perforated muffler using an approximate model and genetic algorithm. International Journal of Acoustics and Vibration, 21(2), 152–163. https://doi.org/10.20855/ijav.2016.21.2405

The reference data are not reproduced here; see the publication.

## Model

- Tube 49 mm in diameter, wall 0.9 mm, perforated over the whole length of a chamber of 164.4 mm in diameter and 257.2 mm long.
- Four tubes: 8.4 % and 25.7 % open area, each with holes of 2.49 mm and 4.98 mm. The picture shows the first one.
- Perforate impedance: the model of Elnady and Åbom, SpectraSim’s default for a through-flow perforated tube, for all four.
- Air at 20 °C (the paper does not give the temperature of the test), no mean flow, anechoic ends; 299 frequencies in 10 Hz steps.

## Result

- Nothing was fitted: geometry from the publication, SpectraSim’s default mesh. The perforate model was chosen before the first run.
- The three mufflers that are partly within the criterion meet its rms limit (3 dB) but have fewer than 90 % of their points within ±3 dB. The largest differences are near the steep resonances.
- With 8.4 % open area and 4.98 mm holes the height of the main peak is not predicted, although its frequency is within 1 %. The cause has not been isolated. The discharge coefficient used by the model was measured for holes of 0.6 to 2.4 mm, so both hole sizes lie outside that range.
- The measurement is Lee’s; the points are read from the figures of the 2016 paper. A small share of the dots, mostly overlapping or next to the drawn curves, could not be separated and is missing.

## Data in this folder

- `spectrasim-1.csv`: Perforated-tube muffler, 8.4 % open area, 2.49 mm holes. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
- `spectrasim-2.csv`: Perforated-tube muffler, 8.4 % open area, 4.98 mm holes. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
- `spectrasim-3.csv`: Perforated-tube muffler, 25.7 % open area, 2.49 mm holes. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
- `spectrasim-4.csv`: Perforated-tube muffler, 25.7 % open area, 4.98 mm holes. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
