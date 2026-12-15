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