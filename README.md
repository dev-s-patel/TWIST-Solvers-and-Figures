# Topological Weitzenböck Invariant Spinor Transitions (TWIST) — Spectral & Spinor Verification Suite

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24312414.svg)](https://doi.org/10.5281/zenodo.24312414)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

Official computational verification suite, Sturm–Liouville radial breathing-mode solver, and spectral diagnostic codebase for the preprint:

> **Topological Weitzenböck Invariant Spinor Transitions (TWIST): Collective-Coordinate Spin-1/2 Quantization, Discrete Dirac-Kähler Lattice Mapping, and Spectral Stability**  
> Author: Dev S. Patel (November 2026)  
> DOI: [10.5281/zenodo.24312414](https://doi.org/10.5281/zenodo.24312414)

---

## 🔭 Overview & Key Physical Results

This repository contains the numerical verification code and multi-panel spectral diagnostic figures for **Topological Weitzenböck Invariant Spinor Transitions (TWIST)**—the topological quantum field-theoretic, discrete spinorial, collective-coordinate rotational quantization, and linear spectral stability Effective Field Theory (EFT) architecture for bosonic 3D chiral-frame solitons (U(x) ∈ SU(2)) stabilized in STEMS:

* **Finkelstein–Rubinstein & 5D WZW Fermionic Statistics:** Uses configuration-space homotopy π₁(C_{Q=odd}) ≅ π₄(SO(3)) ≅ ℤ₂ and an explicit homotopy equivalence between a 2π spatial core rotation and two-soliton exchange to establish double-valued spinorial wave functionals. Extending the chiral-frame EFT via an auxiliary 5D Wess–Zumino–Witten term on M₄ = ∂Ω₅ with π₅(SU(N_f)) ≅ ℤ (N_f ≥ 3) yields the topological Berry phase Φ_WZW = π k Q, enforcing R̂(2π)|ψ_{Q=1}⟩ = −|ψ_{Q=1}⟩ and Pauli exclusion Ψ(x,x) = 0 for k = 1, while three-body Q = 1/3 fractional defects form unique 120° Fermat–Torricelli Y-junction Steiner trees.
* **Discrete Dirac–Kähler Lattice Mapping:** Constructs a discrete Dirac–Kähler operator D_DK = d − δ on inhomogeneous differential forms Φ = ∑_{p=0}^4 φ^(p) across hypercubic p-cells, eliminating Brillouin-zone corner poles and reducing the 16 naive lattice fermion doublers down to four minimal left-ideal Dirac tastes in Cl(1,3).
* **Adkins–Nappi–Witten Collective-Coordinate Spin-1/2 Quantization:** Partitions discrete execution budgets orthogonally (N_total² = N_hop² + N_int²) to recover E² = (pc)² + (m₀ c²)², and quantizes the collective SU(2) isorotation U(x,t) = A(t) U₀(x) A†(t) of the decoupled sub-Planckian STEMS soliton (f_frame ≪ E_P, R_sol = ħc / (e_S f_frame) ≫ l_cell). This yields the exact half-integer rotational spectrum E_J = M_ADM c² + ħ² J(J+1)/(2Λ) for J = 1/2, 3/2, ... without Planck-scale boundary subtractions.
* **Sturm–Liouville Stability & Single-Generation EFT Scope:** Proves linear radial breathing stability via a self-adjoint Sturm–Liouville operator with strictly non-negative scattering spectrum σ(L_SL) = [0, ∞) and finite-box Dirichlet scaling λ̃₁(ξ_max) ≈ (z_{1,D}/ξ_max)² > 0, while demonstrating that 1D spherical Bessel cavity overtones (`1 : 2.8539 : 4.4227` vs. Standard Model leptons `1 : 206.77 : 3477.15`) bound the minimal SU(2) EFT to a single fermion generation.

---

## ⚙️ Solver Architecture & Numerical Diagnostics

* **Function:** Solves the background radial chiral-frame BVP and constructs the self-adjoint Sturm–Liouville effective potential Q(ξ) and fundamental radial breathing eigenmode η₁(ξ) over dimensionless radial coordinate ξ = r / √α₄ using finite-difference eigenvalue discretization (`scipy.linalg.eigh`) alongside spherical Bessel root benchmarking (`scipy.special.jn_zeros`).
* **Verification:** Confirms the absence of tachyonic radial instabilities (λ̃₁ > 0) across all finite box radii, recovering λ̃₁ ≈ 0.1349 at ξ_max = 12.0 (matching the asymptotic Dirichlet Bessel value (z_{1,D}/12.0)² ≈ 0.1345) and verifying the linear-in-n Bessel cavity overtone scaling (`1 : 2.8539 : 4.4227`).
* **Outputs:**
  * `TWIST_Spectral_Diagnostics.png` (High-resolution 300 DPI 2-panel diagnostic figure: (a) Sturm–Liouville effective potential Q(ξ) and fundamental breathing mode η₁(ξ), and (b) 1D spherical Bessel cavity overtone hierarchy vs. the empirical Standard Model charged-lepton mass hierarchy).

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

## 📜 Citation

If you use or verify this computational solver in your research, please cite the TWIST manuscript:

```bibtex
@article{patel2026twist,
  title   = {Topological Weitzenb{\"o}ck Invariant Spinor Transitions (TWIST): Collective-Coordinate Spin-1/2 Quantization, Discrete Dirac-K{\"a}hler Lattice Mapping, and Spectral Stability},
  author  = {Patel, Dev S.},
  year    = {2026},
  month   = {nov},
  doi     = {10.5281/zenodo.24312414},
  url     = {[https://doi.org/10.5281/zenodo.24312414](https://doi.org/10.5281/zenodo.24312414)}
}
```

---

## 📄 License

This project is open-source and distributed under the [MIT License](LICENSE).

