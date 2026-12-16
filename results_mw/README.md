# NIDN Paper Reproduction Results

## Experiment 01 — TRCWA vs. GRCWA

**Date:** 15 December 2026

**Reference:** Gómez et al., Neural Inverse Design of Nanostructures (NIDN), Scientific Reports 12, 22160 (2022).

DOI: https://doi.org/10.1038/s41598-022-26312-w

### Computational environment

- Hardware: NVIDIA RTX 5080 workstation
- Execution device: CPU
- Python: 3.10.22
- PyTorch: 2.7.1+cu128
- CUDA runtime: 12.8
- NumPy: 1.26.4
- SciPy: 1.13.1
- GRCWA: 0.1.2
- Autograd: 1.9.1

### Reproduction results

| Metric | Uniform layers (A.2) | Patterned layers (A.3) |
|---|---:|---:|
| Reflectance MAE | 7.53957579e-05 | 1.77551218e-03 |
| Transmittance MAE | 8.27909181e-05 | 1.64059266e-03 |
| Overall MAE | 7.90933380e-05 | 1.70805242e-03 |
| Published MAE | 7.90e-05 | 1.70e-03 |
| Relative difference | 0.118% | 0.474% |

### Generated figures

- `trcwa_vs_grcwa_uniform.png`
- `trcwa_vs_grcwa_grid.png`

### Reproduction notes

Both experiments show close numerical agreement with the published MAE values using the original notebook configurations.

The uniform-layer notebook specifies a wavelength range of 2–10 μm, whereas the Supplementary Information reports 1–50 μm. This discrepancy remains unresolved.

No electromagnetic solver modifications were made. The notebook output directory was changed to `results_mw/` to distinguish reproduced results.

### Conclusion

The reported RCWA forward solver agreement has been closely reproduced for both uniform and patterned structures using modern PyTorch. This does not yet establish gradient equivalence or GPU numerical accuracy.

---

## Experiment 02 — FDTD, RCWA and TMM Comparison

### Objective

Reproduce the original forward solver comparison provided in `notebooks/FDTD_RCWA_TMM_Comparison.ipynb`.

The experiment compares the reflection, transmission and absorption characteristics of three uniform dielectric slabs using:

- Transfer Matrix Method (TMM)
- Rigorous Coupled-Wave Analysis (TRCWA)
- Finite-Difference Time-Domain (FDTD)

### Computational environment

- Execution device: CPU
- Hardware: NVIDIA RTX 5080 workstation
- Python: 3.10.22
- PyTorch: 2.7.1+cu128
- NumPy: 1.26.4
- SciPy: 1.13.1
- Default numerical precision: Float64
- Permittivity input: Complex64

### Original simulation parameters

| Parameter | TiO₂ | Ta₂O₅ | Si₃N₄ |
|---|---:|---:|---:|
| Thickness (nm) | 380 | 100 | 1000 |
| Wavelength range (nm) | 400–500 | 200–400 | 1000–2000 |
| Frequency samples | 50 | 50 | 50 |
| Number of layers | 1 | 1 | 1 |
| FDTD grid resolution setting | 150 | 150 | 150 |
| FDTD timesteps | 3000 | 1500 | 7500 |
| Source type | Line | Line | Line |
| Pulse type | Continuous | Continuous | Continuous |

### Compatibility modifications

The bundled `notebooks/tmm_core.py` required a compatibility repair for modern SciPy:

- Replaced `scipy.arcsin` with `numpy.emath.arcsin` to preserve complex-valued calculations.
- Replaced `scipy.seterr` with `numpy.seterr`.
- Removed the obsolete SciPy import.

Compatibility commit: `ba47a98`.

An analytical sanity check using a lossless quarter-wave dielectric slab produced:

| Quantity | Analytical | Calculated |
|---|---:|---:|
| Reflectance | 0.36 | 0.3600000000000001 |
| Transmittance | 0.64 | 0.6400000000000001 |
| R + T | 1.00 | 1.0000000000000002 |

The analytical sanity check passed.

### Execution results

- Total computation time: 22 minutes and 37.6 seconds.
- All three material simulations completed.
- All three comparison figures were generated.
- No insufficient-timestep or transient-removal errors were observed in the supplied execution logs.

### FDTD numerical observations

The original FDTD implementation reported several instances where the calculated sum of reflection and transmission exceeded unity.

| Material | Normalisation events shown in logs | Maximum reported R + T | Maximum excess |
|---|---:|---:|---:|
| TiO₂ | 19 | 1.0088 | 0.88% |
| Ta₂O₅ | None shown | — | — |
| Si₃N₄ | 18 | 1.0105 | 1.05% |

The original NIDN implementation normalised these coefficients to satisfy the energy conservation constraint.

These observations are recorded as existing numerical limitations. No changes were made to the FDTD solver, signal processing algorithm, spatial resolution or simulation duration.

### Generated figures

- `titanium_oxide.png`
- `tantalum_pentoxide.png`
- `silicon_nitride.png`

Each figure contains reflectance, transmittance and absorptance spectra calculated using TMM, RCWA and FDTD.

### Reproduction notes

- All original scientific configuration parameters were preserved.
- The figure output directory was changed to `results_mw/`.
- TMM and NIDN may use different wavelength sampling grids. Their respective wavelength coordinates are retained in the original plotting routine.
- The plotted absorptance is calculated as A = 1 − R − T.
- Quantitative spectral agreement between the three methods remains to be assessed.
- This notebook is a related forward solver validation experiment, rather than an exact reproduction of Figure 2 or Supplementary Figure A.4.

### Conclusion

The original FDTD–RCWA–TMM comparison notebook was successfully executed using the modern NIDN environment. All three material comparison figures were generated without modifying the electromagnetic solvers.

Further numerical assessment and solver improvements are deferred until the original paper reproduction experiments have been completed.

---

## Experiment 03 — FDTD Ground-truth Generation and Original FDTD Validation

**Date:** 16 December 2026

**Notebook:** `notebooks/Paper Results/Supplementary - Ground-truth Data Generation FDTD.ipynb`

### Ground-truth generation

| Parameter | Single-layer experiment | Three-layer experiment |
|---|---|---|
| Materials | TiO₂ | TiO₂ / Ge / Ta₂O₅ |
| Nominal layer thickness | 380 nm | 100 nm each |
| Wavelength range | 300–900 nm | 800–1500 nm |
| Spectral samples | 100 | 16 |
| Minimum grid resolution | 100 | 10 |
| FDTD timesteps | 2000 | 400 |
| Source | Continuous line | Continuous line |
| Execution device | CPU | CPU |

Both ground-truth reflection and transmission spectra were successfully generated.

The single-layer spectrum calculation and plotting took 6 minutes and 56.9 seconds.

### Spatial discretisation observation

For the three-layer experiment:

- Effective grid scaling: 12.5
- Spatial grid spacing: 80 nm
- Nominal grid cells per layer: 1.25

The original FDTD implementation reported that the thickness of layer 1 was adjusted from 100 nm to 80 nm due to spatial discretisation.

This represents a 20% thickness deviation for the reported layer. The complete discretised stack geometry remains to be verified.

The original simulation parameters were retained.

### Supplementary Figure A.4 — Original FDTD versus NIDN FDTD

| Parameter | Value |
|---|---|
| Material | TiO₂ |
| Layer thickness | 300 nm |
| Wavelength | 1000 nm |
| Grid spacing | 100 nm |
| FDTD timesteps | 400 |
| Standalone FDTD version | 0.3.5 |
| PyTorch | 2.7.1+cu128 |
| Execution device | CPU |

### Numerical reproduction results

| Metric | Value |
|---|---:|
| Published MAE | 6.88e-07 |
| Reproduced MAE | 6.8809e-07 |
| Approximate absolute difference | 9e-11 |
| Approximate relative difference | 0.0131% |

The reproduced MAE agrees with all three significant figures reported in the Supplementary Information.

### Notebook compatibility correction

The original notebook directly calls `init_fdtd()` without initialising `cfg.FDTD_grid_scaling`.

The existing NIDN `_compute_fdtd_grid_scaling(cfg)` function was called explicitly before grid initialisation.

No electromagnetic solver code or physical configuration parameters were modified.

### Additional observations

The original relative error plotting expression divides the absolute signal difference by the signed reference signal. This may produce negative relative errors or singularities near zero crossings.

The original MAE calculation is unaffected.

### Conclusion

Supplementary Figure A.4 has been successfully reproduced. Together with the previous RCWA validation experiments, all three supplementary solver comparison MAE values have now been closely reproduced.

Agreement between the newly generated ground-truth spectra and the original inverse design targets remains to be assessed. Numerical convergence studies and solver improvements are deferred until after paper reproduction.