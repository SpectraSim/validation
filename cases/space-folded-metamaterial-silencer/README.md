# Space-folded metamaterial duct silencer

SpectraSim against the **measured transmission**. Full description and charts: https://spectrasimulations.com/validation/space-folded-metamaterial-silencer/

**Key result:** 630 Hz: start of the stop band (τ below 0.1), against 636 Hz measured; in the stop band the TL is 8 dB too high

## Reference

Lloyd, J. (2025). Compact space-folded multi-resonator duct silencer with broadband noise reduction and minimal flow disturbance. M.S. thesis, Rowan University (no DOI found). https://rdw.rowan.edu/etd/3421

The reference data are not reproduced here; see the publication.

## Model

- Duct 100 mm in diameter, open for the flow; five cells of five folded slits each (25 resonators), slits 7.6 mm wide with 2 mm walls; cell widths 57 to 73 mm in 4 mm steps; 325 mm long and 200 mm in outside diameter, as in the thesis.
- The path of the folded slits is read from the thesis’s cross-section drawing; it reproduces the stated length and diameter.
- Full 3-D model, 219 506 unknowns; a coarser mesh changes the mean TL from 650 to 2000 Hz by 0.2 dB.
- Air at 20 °C (the thesis gives no test temperature), rigid walls without viscous or thermal boundary-layer losses, no mean flow, anechoic ends; 191 frequencies in 10 Hz steps.

## Result

- The start of the stop band agrees within 1 %: 630 Hz against 636 Hz measured and 622 Hz in the thesis’s model. Nothing was fitted.
- Below the stop band the maxima (about 290 and 500 Hz) and minima (about 420 and 590 Hz) are where the measurement and the thesis’s model put them; the rms τ difference is 0.154 against the measurement and 0.076 against the model.
- In the stop band SpectraSim gives a mean TL of 44.3 dB from 650 to 2000 Hz and 51.3 dB from 900 to 1250 Hz; the thesis states 36.3 and 42.8 dB measured. The model is about 8 dB too high there, outside the ±3 dB criterion. The thesis’s own model also gives τ close to zero in the stop band, and it reports that removing its losses changes its result little, so the gap is most likely in the test rig or the printed part; this has not been proven.
- SpectraSim shows one narrow peak at 1030 Hz (τ 0.65 at the 10 Hz step) that neither thesis curve has. It is an acoustic mode of the slits of cells 2 to 4, 0.54 Hz wide (Q about 1900), found on both meshes. The model has no boundary-layer losses; an estimate (not computed) of those losses in 7.6 mm slits would lower the peak to τ of about 0.0004.
- The grazing-flow results of the thesis are not compared: this model has no flow.

## Data in this folder

- `spectrasim-1.csv`: Space-folded metamaterial duct silencer (25 folded slit resonators). Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission coefficient τ.
