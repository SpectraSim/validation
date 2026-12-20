# Splitter silencer above the plane-wave range

SpectraSim against the **the analytic mode-matching solution of Kirby and Lawrie (2005)**. Full description and charts: https://spectrasimulations.com/validation/splitter-silencer-multimodal/

**Key result:** 0.3–2 dB: TL difference, multimodal incident field, 20 Hz to 4 kHz

## Reference

Kirby, R. and Lawrie, J. B. (2005). A point collocation approach to modelling large dissipative silencers. Journal of Sound and Vibration, 286(1–2), 313–339. https://doi.org/10.1016/j.jsv.2004.10.016

The reference data are not reproduced here; see the publication.

## Model

- Duct 2 m wide, silencer 2 m long; a central splitter 0.5 m thick and linings 0.5 m thick on both walls; bulk-reacting absorbent, Delany–Bazley, 8000 Pa·s/m².
- The paper keeps the modes symmetric about the duct centreline, so half the duct is modelled with the centreline as a rigid wall; a thin 2-D slab, 0.5 m ducts on both sides, 160 frequencies from 20 Hz to 4 kHz (24 propagating modes at the top).
- Incident field: the plane wave, and every propagating mode with equal modal energy density, in phase at the silencer entrance, each mode positive on the centreline.

## Result

- Above the first cut-on (172 Hz) a plane-wave prediction is not the whole answer: with all modes incident the silencer attenuates up to 20 dB more here, and both curves are reproduced.
- The in-phase multimodal result depends on the sign and phase conventions of the modes; of the four phase choices we tried, the one stated here is the closest to the paper’s curve (within about 2 dB). The paper’s own choice has not been confirmed. SpectraSim also offers uncorrelated (random-phase) modes, which need no convention.
- The paper’s values are read from its figure, about ±1–2 dB.

## Data in this folder

- `spectrasim-1.csv`: Splitter silencer (Kirby & Lawrie 2005, Silencer A). Columns: series (SpectraSim curve), x = Frequency (Hz), y = Transmission loss (dB).
