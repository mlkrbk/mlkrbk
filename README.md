# Melike Nur Erbek

Physics MSc graduate focused on scientific computing, data analysis and research software.

## Selected projects and contributions

### [Newtrinos.jl](https://github.com/Newtrinos-org/Newtrinos.jl)

Contributed [JUNO](https://github.com/Newtrinos-org/Newtrinos.jl/blob/main/src/experiments/juno/juno.jl) and [TAO](https://github.com/Newtrinos-org/Newtrinos.jl/blob/main/src/experiments/juno/tao.jl) detector models and [analysis tools](https://github.com/Newtrinos-org/Newtrinos.jl/blob/main/src/analysis/analysis_tools.jl) to a Julia framework for global neutrino data analysis during my master's research.


### [Muograph](https://github.com/mlkrbk/muograph)

Independent computational studies and software development using the open-source [Muograph framework](https://github.com/MaximeLagrange/muograph) for muon scattering tomography.

**Computational research**

- [Geant4 reconstruction benchmark](https://github.com/mlkrbk/muograph/blob/research/geant4-bca-benchmark/research/README.md): Developed a controlled Geant4 simulation and evaluated PoCA-based scoring, angle-only clustering and the Binned Clustering Algorithm (BCA) against known material distributions.

- [Detector-noise robustness](https://github.com/mlkrbk/muograph/blob/research/geant4-bca-benchmark/research/12_geant4_bca_noise_robustness_clean.ipynb): Investigated reconstruction performance across 30 detector-position-noise realisations using voxel-level statistical analysis.

- Analysis of cosmic muon simulation data, track reconstruction, tracking efficiency, angular resolution, scattering-angle distributions and voxel-based 3D imaging.

**Software contributions**

- [PoCA reconstruction](https://github.com/mlkrbk/muograph/blob/fix/poca-parallel-mask-clean/muograph/reconstruction/poca.py): Implemented a rotation-invariant parallel-track filtering criterion using the normalised cross product, with [regression tests](https://github.com/mlkrbk/muograph/blob/fix/poca-parallel-mask-clean/muograph/test/test_poca.py) covering rotation invariance, vector scaling and numerical edge cases.

- [Device selection](https://github.com/mlkrbk/muograph/blob/fix/apple-silicon-device/muograph/utils/device.py): Implemented explicit device selection and safe CPU defaults, supporting execution on Apple Silicon.

### [Silicon-strip laboratory data](https://github.com/mlkrbk/silicon-strip-lab-data)

A Python data-management workflow built around silicon-strip detector measurements from my master’s laboratory coursework. Combines analysis, metadata and validation with an eLabFTW integration, and includes measurement plots and aggregate results.
