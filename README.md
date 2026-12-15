# GPR Processing Critical Evaluation — Geophysics Upgrade

Companion experiments for the manuscript *"Hybrid Processing for GPR Imaging:
A Critical Evaluation from Simulation to Field Data"* (upgraded version).

This repository extends the original archived study
(https://doi.org/10.5281/zenodo.23313735) with predictive theory and
additional benchmarks:

| Experiment | Content | Status |
|---|---|---|
| **A** | Identifiability of diffraction-based velocity estimates: Fisher-information theory, Monte Carlo blind-fit validation over depth × aperture × antenna-separation grids, prediction of the two accepted field events' acceptance intervals | complete |
| **B** | Dual-frequency LF/HF field cross-validation on profile ld-pm01001: exact LF reproduction, blind HF replication, targeted HF picks and joint LF+HF velocity fit (raw SEG-Y not redistributable) | complete |
| **C** | gprMax v4 FDTD heterogeneous-permittivity benchmark: velocity scatter and bias vs. heterogeneity strength, ray-theory cross-prediction, grid-convergence control | complete |
| **D** | Analytical spectral-leakage theory for probability-based weighting (gain ratio vs. fractional DFT-bin offset) | complete |
| **E** | Packaging of the audit code and benchmark suite (this repository) | complete |

## Layout

```
code/      One self-contained, seeded script per experiment (MIT licence)
figures/   Publication figures: 600 dpi PNG + vector PDF (fonts embedded)
tables/    Machine-readable CSV tables behind every figure
logs/      JSON logs: parameters, seeds, package versions, headline numbers
models/    Synthetic gprMax inputs (geometry HDF5, .in files, material
           database). Per-trace FDTD outputs (bscan_*.h5) are regenerable
           and excluded from GitHub by .gitignore
data/      Raw field data placed here locally; NOT committed to GitHub
           (institutional restriction; available from the corresponding
           author on reasonable request)
```

## Reproducing

```bash
pip install -r code/requirements.txt
python code/A_velocity_identifiability.py --nreal 200
python code/D_leakage_theory.py
python code/C_fdtd_heterogeneity.py          # needs gprMax (see below)
python code/B_dual_frequency.py              # needs local field SEG-Y
```

Every script fixes its random seed, writes its outputs to `figures/`,
`tables/` and `logs/`, and prints the headline numbers quoted in the
manuscript. Experiments A, C and D run without any external data.

### gprMax installation note (Windows)

`pip install gprmax` provides gprMax v4 wheels (Python 3.11–3.13). If the
wheel fails to import with a missing OpenMP DLL, install the Microsoft
VC runtime (`pip install msvc-runtime`) and copy `vcomp140.dll` from the
Python root into `site-packages/gprMax/cython/` under the hashed name the
extension expects (e.g. `vcomp140-f96f3a14d88d8846f31f3ab38a490304.dll`).
Experiment C was run with gprMax 4.0.2.

### Field data (experiment B)

Place the dual-frequency SEG-Y profiles under
`SEG Y Data/HHYPM01/SEGY_20260910_103726/SEGY_20260910_103726/ld-pm01001_20260910_090715/`
(LF and HF channels plus metadata CSV). The data are subject to
institutional agreements and are not redistributed here; requests go to
the corresponding author.

## Key parameters (from verified acquisition metadata)

- LF channel: antenna separation h = 0.244 m, dt = 0.122 ns, 2,138 traces,
  trace spacing 0.010 m, 100 ns window.
- HF channel: h = 0.070 m, dt = 0.061 ns, 40 ns window.
- Velocity upper bound: c = 0.299792458 m/ns.
- RMS travel-time acceptance criterion: 0.244 ns.
- Experiment C: domain 4.0 × 2.6 m, dx = 0.02 m (control at 0.01 m),
  mean εr = 6.25 (v = 0.12 m/ns), σ = 1e-3 S/m, Gaussian random εr fields
  with 0.15 m correlation length, three PEC cylinders (r = 0.03 m) at
  0.4/0.7/1.0 m depth, 61 common-offset traces at 0.05 m, 0.4 GHz Ricker,
  40 ns window, ground-coupled antennas.

## Licence

MIT (see LICENSE). Field data are excluded (institutional agreements).
