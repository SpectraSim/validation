# SpectraSim validation cases

Results of [SpectraSim](https://spectrasimulations.com), desktop software for muffler and silencer simulation (3-D finite-element acoustics, CFD
pressure drop, heat transfer and vibro-acoustics), compared with measurements, exact solutions and another finite-element code.
Each folder describes the model and gives SpectraSim's own curves as CSV. The reference data are cited, not copied: get
them from the publication named in each case.

Acceptance criterion against measurement: within ±3 dB over the measured range (rms difference at most 3 dB and at least
90 % of the points within ±3 dB). Every case states its difference, including the cases outside the criterion.

| Case | Reference | Key result | Web page |
|---|---|---|---|
| [Space-folded metamaterial duct silencer](cases/space-folded-metamaterial-silencer/) | measured transmission | 630 Hz: start of the stop band (τ below 0.1) | [page](https://spectrasimulations.com/validation/space-folded-metamaterial-silencer/) |
| [Splitter silencer against measured insertion loss](cases/splitter-silencer-insertion-loss/) | measured insertion loss | 2.7 dB: rms difference | [page](https://spectrasimulations.com/validation/splitter-silencer-insertion-loss/) |
| [Fibre-filled perforated-tube silencers](cases/fibre-filled-silencers/) | measured transmission loss | 1.6 to 2.2 dB: rms difference for three of the four silencers tested | [page](https://spectrasimulations.com/validation/fibre-filled-silencers/) |
| [Four perforated-tube mufflers](cases/perforated-tube-mufflers/) | measured transmission loss | 1.5 to 2.7 dB: rms difference over the four mufflers | [page](https://spectrasimulations.com/validation/perforated-tube-mufflers/) |
| [Helmholtz resonator against measurement](cases/helmholtz-resonator/) | measured transmission loss | 0.21 dB: median difference from the measured TL | [page](https://spectrasimulations.com/validation/helmholtz-resonator/) |
| [Dual Helmholtz resonator](cases/dual-helmholtz-resonator/) | measured transmission loss | 0.53 dB: median difference from the measured TL | [page](https://spectrasimulations.com/validation/dual-helmholtz-resonator/) |
| [Expansion chamber against measurement](cases/expansion-chamber-measured/) | measured transmission loss | 1.4 dB: median difference from the measured TL | [page](https://spectrasimulations.com/validation/expansion-chamber-measured/) |
| [Long perforated-tube silencer](cases/perforated-tube-silencer-long/) | measured transmission loss | 0.79 dB: rms difference from the measured TL | [page](https://spectrasimulations.com/validation/perforated-tube-silencer-long/) |
| [Dissipative silencer with E-glass fibre](cases/dissipative-silencer/) | measured transmission loss | 2.1 dB: rms difference from 150 to 1500 Hz | [page](https://spectrasimulations.com/validation/dissipative-silencer/) |
| [Parallel-baffle (splitter) silencer](cases/parallel-baffle-silencer/) | measured transmission loss (Mechel, Formulas of Acoustics, J.22) | 1.37 dB: TL rms difference | [page](https://spectrasimulations.com/validation/parallel-baffle-silencer/) |
| [Splitter silencer above the plane-wave range](cases/splitter-silencer-multimodal/) | the analytic mode-matching solution of Kirby and Lawrie (2005) | 0.3–2 dB: TL difference | [page](https://spectrasimulations.com/validation/splitter-silencer-multimodal/) |
| [Hybrid reactive-dissipative splitter silencer](cases/hybrid-splitter-silencer/) | the predictions of Williams, Åbom, Kirby and Hill (2017) | about 1.3 kHz: upper limit of the resonance peaks | [page](https://spectrasimulations.com/validation/hybrid-splitter-silencer/) |
| [Pod silencer with absorbing pod and lining](cases/pod-silencer/) | the paper’s own plane-wave theory (Munjal, 2003), solved again with the same inputs | 1.3 dB: TL rms difference below the 1.7 kHz cut-on | [page](https://spectrasimulations.com/validation/pod-silencer/) |
| [Muffler with an extended-tube chamber](cases/extended-tube-muffler/) | the same model in a commercial finite-element code | 0.12 dB: TL rms difference | [page](https://spectrasimulations.com/validation/extended-tube-muffler/) |
| [Expansion chamber against the exact 1-D solution](cases/expansion-chamber/) | exact one-dimensional solutions | 0.38 dB: below 0.4 of the first cross-mode cut-on | [page](https://spectrasimulations.com/validation/expansion-chamber/) |
| [Breakout noise of sheet-metal ducts](cases/duct-breakout-noise/) | measured breakout transmission loss | 1.2 dB: rms difference | [page](https://spectrasimulations.com/validation/duct-breakout-noise/) |

More: [validation overview](https://spectrasimulations.com/validation/) · [machine-readable summary](https://spectrasimulations.com/validation.json) ·
[fact sheet](https://spectrasimulations.com/fact-sheet/) · [LinkedIn](https://www.linkedin.com/company/spectrasim)

## Licence

Data and text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), © Spectra Simulations LLC. Cite as
"SpectraSim validation cases, Spectra Simulations LLC, https://spectrasimulations.com/validation/".
