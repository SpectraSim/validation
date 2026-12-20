# Dissipative silencer with E-glass fibre

SpectraSim against the **measured transmission loss**. Full description and charts: https://spectrasimulations.com/validation/dissipative-silencer/

**Key result:** 2.1 dB: rms difference from 150 to 1500 Hz; 77 % of the points within ±3 dB

## Reference

Kirby, R. (2001). Simplified techniques for predicting the transmission loss of a circular dissipative silencer. Journal of Sound and Vibration, 243(3), 403–426. https://doi.org/10.1006/jsvi.2000.3425

The reference data are not reproduced here; see the publication.

## Model

- Perforated tube 74 mm in diameter in a chamber of 152.4 mm in diameter and 315 mm long.
- Perforate: 26.3 % open area, 3.5 mm holes, 1 mm thick; Kirby and Cummings impedance with the porous-backing term for the fibre behind the holes (not the default perforate model).
- E-glass fibre: flow resistivity (30 716 Pa·s/m² at 120 kg/m³) and bulk acoustic constants as given by the author; the author’s low-frequency correction (below about 130 Hz) is not applied.
- Air at 20 °C (the paper does not give the temperature of the test), no mean flow, anechoic ends.

## Result

- This case is only partly within the ±3 dB criterion: the differences above 3 dB lie above 1.1 kHz. Nothing was fitted.
- The comparison covers 150 to 1500 Hz, the range in which the author calls the measurement reliable.
- The author’s own prediction with the perforate included is also below the measurement above about 1 kHz. The cause has not been isolated. SpectraSim’s no-flow hole end correction differs from the one printed in the paper.
- The measured curve was read from the vector drawing of the accepted manuscript.

## Data in this folder

- `spectrasim-1.csv`: Dissipative silencer, E-glass fibre (silencer A). Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
