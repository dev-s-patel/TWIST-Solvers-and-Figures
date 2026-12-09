# Topological Weitzenböck Invariant Spinor Transitions (TWIST) — Solvers & Figures

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24312414.svg)](https://doi.org/10.5281/zenodo.24312414)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

Official computational verification suite, variational Sturm–Liouville radial breathing-mode solver, coupled Skyrme–Dirac core co-localization solver, and diagnostic figure codebase for the preprint:

> **Topological Weitzenböck Invariant Spinor Transitions (TWIST): Collective-Coordinate Spin-1/2 Quantization, Discrete Dirac–Kähler Lattice Mapping, Core Co-Localization, and Spectral Stability**  
> **Author:** Dev S. Patel (December 2026)  
> **DOI:** [10.5281/zenodo.24312414](https://doi.org/10.5281/zenodo.24312414)

---

## 🔭 Overview & Key Physical Results

This repository contains the reproducible Python numerical solvers and multi-panel diagnostic figures for **Topological Weitzenböck Invariant Spinor Transitions (TWIST)**—the topological quantum field-theoretic, discrete spinorial, core-binding, collective-coordinate rotational quantization, and linear spectral stability Effective Field Theory (EFT) architecture for bosonic 3D chiral-frame solitons (`U(x) ∈ SU(2)`) stabilized in **STEMS**:

* **Finkelstein–Rubinstein & 5D WZW Fermionic Statistics:** Uses configuration-space homotopy (`π₁(C_{Q=odd}) ≅ ℤ₂`), `L₄(SO(3)) ≅ ℤ₂`, and an explicit homotopy path equivalence between a `2π` spatial core rotation and two-soliton spatial interchange to show that odd-winding topological sectors admit double-valued spinorial wave functionals. Extending the chiral-frame EFT via an auxiliary 5D Wess–Zumino–Witten term on `M₄ = ∂Ω₅` yields the topological Berry phase `Φ_WZW = π k Q`, enforcing `R̂(2π)|ψ⟩ = (−1)^Q |ψ⟩ = −|ψ⟩` and Pauli exclusion `|ψ(x,x)⟩ = 0` for `k = 1`. For three-body fractional configurations, non-Abelian `SU(2)` Wilson-loop flux networks form unique `120°` Fermat–Torricelli Y-junction Steiner trees.
* **Discrete Dirac–Kähler Lattice Mapping:** Constructs a discrete covariant Dirac operator `S_D = d − δ` on inhomogeneous differential forms `Φ = ∑_{p=0}^4 φ^(p)` across hypercubic `S¹` cells (`ℓ_cell ≈ 2.6914 × 10⁻³⁵ m`), resolving the 16-fold Nielsen–Ninomiya fermion-doubling theorem on Brillouin-zone corner poles via non-degenerate staggered Bloch eigenvalues and reducing the 16-fold naive lattice fermion doubling down to four minimal lattice ideals of `Cl(1,3)`.
* **Adkins–Nappi–Witten Collective-Coordinate Spin-1/2 Quantization:** Partitions discrete execution budgets orthogonally (`N_tot² = N_rot² + N_int²`) to recover `E² = (pc)² + (m₀c²)²`, and quantizes the collective `SU(2)` orientation `U(x,t) = A(t) U₀(x⃗) A†(t)` of the decoupled `J_z = ±1/2` sector with moment of inertia `I_sol = (ℏ/c) · Λ̃ / (e_S³ f_frame)`. This yields the exact half-integer rotational spectrum `E_J = M_ADM c² + J(J+1) / (2 I_sol)` (`J = 1/2, 3/2, …`) directly at sub-MeV charged-lepton scales without Planck-scale boundary subtraction.
* **Coupled Skyrme–Dirac Core Co-Localization:** Solves the coupled radial boundary-value problem for the bound grand-spin 1/2 (`K = J + I = 0`) Dirac zero-mode inside the hedgehog soliton core (`x ∈ [10⁻⁶, 18.0]`), verifying `99.87%` Bhattacharyya spatial co-localization at the benchmark coupling (`α_bm = 0`, `M̃ = 1.2`, `Ẽ/M̃ = +0.26317`, `Λ̃_kin(eff) = 0.99876`) and `99.87%` co-localization under full unquenched classical backreaction (`e_S = 5.45`, `α_br = 2.364`, `Ẽ/M̃ = −0.02013`, `Λ̃_kin(gen) = 0.99672`), remaining within `93.88%–99.05%` across the supercritical coupling window `M̃ ∈ [0.8, 2.0]`.
* **Sturm–Liouville Radial Breathing Stability & Single-Generation EFT Scope:** Proves linear dynamical stability via a self-adjoint variational Sturm–Liouville operator whose spectrum is strictly non-negative (`σ(L_SL) = [0, ∞)`), while showing that 1D spherical Bessel cavity overtones (`1 : 2.8539 : 4.4227`) bound the minimal `SU(2)` chiral-frame EFT to a single fermion generation.

---

## 📁 Repository Structure & Solvers

```text
TWIST-Solvers-and-Figures/
├── Numerical Sturm-Liouville Spectral Solver/
│   ├── run_twist_spectral_solver.py
│   └── TWIST_Spectral_Diagnostics.png
├── Soliton-Spinor Core Co-Localization Solver/
│   ├── soliton_spinor_overlap.py
│   └── TWIST_Spinor_Overlap.png
├── .gitattributes
└── README.md
```

### 1. Numerical Sturm–Liouville Spectral Solver
* **Script:** `Numerical Sturm-Liouville Spectral Solver/run_twist_spectral_solver.py`
* **Method:** Computes the ground-state hedgehog profile `F₀(x)` via 4th-order Lobatto IIIA collocation (`scipy.integrate.solve_bvp`) and diagonalizes the exact variational Sturm–Liouville operator `L_SL(η_r) = λ̃ x² η_r` via centered second-order finite differences across multiple outer box radii `x_max ∈ {12.0, 18.0, 24.0}`.
* **Run Command:**
  ```bash
  cd "Numerical Sturm-Liouville Spectral Solver"
  python run_twist_spectral_solver.py
  ```
* **Output Figure:** `TWIST_Spectral_Diagnostics.png` (300 DPI two-panel figure showing `Q(x)`, `S_eff(x)`, and Bessel cavity ratios).

![TWIST Spectral Diagnostics](Numerical%20Sturm-Liouville%20Spectral%20Solver/TWIST_Spectral_Diagnostics.png)

### 2. Soliton–Spinor Core Co-Localization Solver
* **Script:** `Soliton-Spinor Core Co-Localization Solver/soliton_spinor_overlap.py`
* **Method:** Integrates the coupled Skyrme–Dirac radial boundary-value system for the `K = 0` bound fermion zero-mode `(g(x), f(x))` and backreacted hedgehog profile `F(x)` on `x ∈ [10⁻⁶, 18.0]`, evaluating the generalized Derrick virial balance `V(M̃) = I₂ / (I₄ + α_br E_{kin,D})` and Bhattacharyya core overlap `O_core = ∫₀^∞ √(ρ_sol(x) ρ_spin(x)) dx`.
* **Verification Benchmarks (`M̃ = 1.2`):**

| Coupling Regime (`M̃ = 1.2`) | Bound Eigenvalue (`Ẽ/M̃`) | `Λ̃_kin` | Virial Balance `V(M̃)` | Bhattacharyya Overlap `O_core` |
| :--- | :---: | :---: | :---: | :---: |
| Quenched background (`α_br = 0`) | `+0.26317` | `0.99876` | `1.0000` | `99.87%` |
| Unquenched (`α_br = 1.0`) | `+0.12512` | `0.99824` | `1.0000` | `99.87%` |
| Unquenched (`e_S = 5.45`, `α_br = 2.364`) | `−0.02013` | `0.99672` | `1.0000` | `99.87%` |

* **Run Command:**
  ```bash
  cd "Soliton-Spinor Core Co-Localization Solver"
  python soliton_spinor_overlap.py
  ```
* **Output Figure:** `TWIST_Spinor_Overlap.png` (300 DPI two-panel figure showing radial density co-localization and overlap stability across `M̃ ∈ [0.7, 2.5]`).

![TWIST Spinor Overlap](Soliton-Spinor%20Core%20Co-Localization%20Solver/TWIST_Spinor_Overlap.png)

---

## 📦 Requirements

* Python ≥ 3.8
* `numpy >= 1.24.0`
* `scipy >= 1.10.0`
* `matplotlib >= 3.7.0`

Install all dependencies via `pip`:

```bash
pip install numpy scipy matplotlib
```

---

## 🔗 Companion Framework Preprints

| Framework | Scope & Interface with TWIST | Zenodo DOI |
| :--- | :--- | :--- |
| **STEMS** | Classical chiral-frame soliton existence, Derrick bypass, and scale decoupling (`f_frame ≪ E_P`) | [10.5281/zenodo.24283439](https://doi.org/10.5281/zenodo.24283439) |
| **CAST** | Discrete causal cellular kinematics and Bekenstein–Hawking scale calibration (`ℓ_cell`) | [10.5281/zenodo.24711241](https://doi.org/10.5281/zenodo.24711241) |
| **SCALE** | Wilsonian & Litim-regulated FRG flow generating the infrared plateau (`f_frame(∞) ~ 5–10 keV`) | [10.5281/zenodo.24825564](https://doi.org/10.5281/zenodo.24825564) |
| **TRACE** | Multi-soliton `SU(2)` singlet correlations and Tsirelson bound saturation across axial-torsion filaments | — |
| **GAUGE** | Callan–Witten `U(1)_em` gauging, point-charge singularity removal, and lepton `g`-factor scaling | — |
| **CHORD** | Three-generation charged-lepton mass hierarchy via `SU(3)` root embeddings and `ℤ₃` WZW holonomy | — |

---

## 📖 Citation

If you use or verify this computational solver suite in your research, please cite the **TWIST** manuscript:

```bibtex
@article{patel2026twist,
  title   = {Topological Weitzenb{\"o}ck Invariant Spinor Transitions (TWIST): Collective-Coordinate Spin-1/2 Quantization, Discrete Dirac-K{\"a}hler Lattice Mapping, Core Co-Localization, and Spectral Stability},
  author  = {Patel, Dev S.},
  year    = {2026},
  month   = {dec},
  doi     = {10.5281/zenodo.24312414},
  url     = {[https://doi.org/10.5281/zenodo.24312414](https://doi.org/10.5281/zenodo.24312414)}
}
```

---

## 📄 License

This project is open-source and distributed under the [MIT License](LICENSE).
