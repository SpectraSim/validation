# Fibre-filled perforated-tube silencers

SpectraSim against the **measured transmission loss**. Full description and charts: https://spectrasimulations.com/validation/fibre-filled-silencers/

**Key result:** 1.6 to 2.2 dB: rms difference for three of the four silencers tested; the fourth (4.4 dB) is outside the ±3 dB criterion

## Reference

Lee, I. (2005). Acoustic characteristics of perforated dissipative and hybrid silencers. PhD dissertation, The Ohio State University (no DOI found). http://rave.ohiolink.edu/etdc/view?acc_num=osu1117631229

The reference data are not reproduced here; see the publication.

## Model

- Tube 49 mm in diameter, wall 0.9 mm, holes 2.49 mm, perforated over the whole length of a chamber of 164.4 mm in diameter and 257.2 mm long. The chamber is filled with fibre. The picture shows 8.4 % open area.
- Four combinations were computed: 8.4 % and 25.7 % open area, each with 100 and 200 kg/m³ of fibre. Three have a chart; the fourth is described under “How to read the result”.
- Fibre: the characteristic impedance and wavenumber measured by the author on the same fibre, entered as user constants, and the flow resistivity given in the dissertation.
- Perforate impedance: Kirby and Cummings with the porous-backing term for the fibre behind the holes (not the default perforate model).
- Air at 20 °C and 100 mm pipes are assumed; no mean flow, anechoic ends, 10 Hz steps.

## Result

- Nothing was fitted to the measured transmission loss: SpectraSim’s default mesh, and all choices were made before the first run of these models. The comparison covers 100 to 3200 Hz, the range of the author’s fibre fits. The models with 200 kg/m³ were solved again from 100 Hz, because the first run of the 8.4 % model, which started below that range, failed the energy check at 20 Hz.
- The fourth silencer, 8.4 % open area with 200 kg/m³, is outside the criterion: rms 4.4 dB, 39 % of the points within ±3 dB, largest difference 8.7 dB. Its main peak is 45.3 dB at 970 Hz against 53.4 dB at 1028 Hz measured.
- The computed main peaks of all four silencers are 5 to 9 % low in frequency. The cause has not been isolated.
- The author also measured the impedance of holes in contact with this fibre. SpectraSim cannot take those values as an input, so the general Kirby and Cummings model is used instead; part of the differences may come from this.
- The perforate model was measured for open areas of 20 to 27 %. Both silencers with 8.4 % are outside that range; whether this explains their larger differences has not been tested.
- The measured points are read from the vector drawings of the dissertation; short pieces of the lines could not be read.

## Data in this folder

- `spectrasim-1.csv`: Fibre-filled silencer, 25.7 % open area, 100 kg/m³. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
- `spectrasim-2.csv`: Fibre-filled silencer, 25.7 % open area, 200 kg/m³. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
- `spectrasim-3.csv`: Fibre-filled silencer, 8.4 % open area, 100 kg/m³. Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
