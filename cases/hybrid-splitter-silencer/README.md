# Hybrid reactive-dissipative splitter silencer

SpectraSim against the **the predictions of Williams, Åbom, Kirby and Hill (2017)**. Full description and charts: https://spectrasimulations.com/validation/hybrid-splitter-silencer/

**Key result:** about 1.3 kHz: upper limit of the resonance peaks, as in the paper

## Reference

Williams, P. T., Åbom, M., Kirby, R. and Hill, J. (2017). The influence of higher order incident modes on the performance of a hybrid reactive-dissipative splitter silencer. Proceedings of Meetings on Acoustics, 030012. https://doi.org/10.1121/2.0000636

The reference data are not reproduced here; see the publication.

## Model

- Duct 0.8 m wide; three splitters 130 mm thick, each an absorbent nose (rock wool, Delany–Bazley) behind a perforated sheet, a perforated neck and a closed channel 1.65 m long.
- Perforates: Kirby–Cummings model, 27 % open area, 3 mm holes in 1.6 mm sheet.
- A thin 2-D slab; five dimensions the paper does not give were assumed.

## Result

- The closed channels are quarter-wave resonators: peaks at the odd harmonics of about 50 Hz, up to about 1.3 kHz as in the paper.
- With all propagating modes incident the peaks above the first cut-on are lower and broader than with a plane wave, as the paper shows.
- Because dimensions were assumed, this case is a qualitative check only.

## Data in this folder

- `spectrasim-1.csv`: Hybrid splitter silencer (Williams et al. 2017, Silencer 1). Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
