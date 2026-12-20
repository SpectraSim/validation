# Splitter silencer against measured insertion loss

SpectraSim against the **measured insertion loss**. Full description and charts: https://spectrasimulations.com/validation/splitter-silencer-insertion-loss/

**Key result:** 2.7 dB: rms difference, partly within the ±3 dB criterion; peak too high, and the other three silencers of the series are outside

## Reference

Kirby, R., Amott, K., Williams, P. T. and Duan, W. (2014). On the acoustic performance of rectangular splitter silencers in the presence of mean flow. Journal of Sound and Vibration, 333(24), 6295–6311. https://doi.org/10.1016/j.jsv.2014.07.001

The reference data are not reproduced here; see the publication.

## Model

- Splitter 300 mm thick and 600 mm long, airways of 150 mm on each side (one 600 mm period); 50 % open area. The picture shows this period with the flat ends of the model; the duct height and the length of the ducts are illustrative, and the holes of the perforated sheet are not drawn.
- Half a splitter and half an airway are modelled as a 10 mm thick slab with rigid symmetry walls, between 0.4 m long ducts with anechoic ends.
- Rock wool: the flow resistivity and bulk acoustic properties measured by the authors.
- Perforated sheet: 27 % open area, 3 mm holes, 1.6 mm thick; Kirby and Cummings impedance with the porous-backing term for the fibre behind the holes. The additional hole-interaction factor of the paper is not in the model.
- Incident plane wave, because the test rig has a modal filter for it. Flat rigid splitter ends instead of the bull-nose fairings; the paper finds that its fairings have little effect without flow, except for silencer D at high frequency.
- Air at 20 °C is assumed; no mean flow. Each band is averaged over three frequencies.

## Result

- This case is only partly within the ±3 dB criterion: the rms difference is below 3 dB, but 84 % of the bands, not 90 %, are within ±3 dB. Nothing was fitted.
- The main peak is too high: at 500 Hz SpectraSim gives 18.7 dB against 9.9 dB measured, the largest difference (8.8 dB). At 400 Hz it is 5.9 dB too high. The authors’ own calculation has the same kind of peak (16.1 dB at 500 Hz). The cause has not been isolated.
- All four silencers of the paper’s no-flow comparison were computed. The other three are outside the criterion and have no chart here: A (50 % open area, 1.8 m long) rms 3.8 dB, C (38.5 %, 1.2 m) 3.9 dB and D (20 %, 0.6 m) 10.2 dB. The authors’ calculation is also too high at the peaks of A and C, and for D at medium to high frequency; the paper discusses possible causes of this for low open areas but does not settle them.
- A first evaluation wrongly used all the modes that can travel in the duct. It was replaced, from the same solution, by the plane wave of the test.
- The measurement is an insertion loss; the paper, following ISO 7235, takes it as equal to the transmission loss.
- The comparison covers 19 bands from 50 Hz to 4 kHz. The 63 Hz point lies at the bottom edge of the figure and could not be read.

## Data in this folder

- `spectrasim-1.csv`: Splitter silencer B, 50 % open area, 0.6 m. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission / insertion loss (dB).
