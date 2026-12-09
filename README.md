# Topological Weitzenböck Invariant Spinor Transitions (TWIST)

Official computational verification suite, variational Sturm–Liouville radial breathing-mode solver, coupled Skyrme–Dirac core co-localization solver, and diagnostic figure codebase for the preprint:

> **Topological Weitzenböck Invariant Spinor Transitions (TWIST): Collective-Coordinate Spin-1/2 Quantization, Discrete Dirac-Kähler Lattice Mapping, Core Co-Localization, and Spectral Stability**  
> **Author:** Dev S. Patel (December 2026)  
> **DOI:** [10.5281/zenodo.24312414](https://doi.org/10.5281/zenodo.24312414)

---

## 🔭 Overview & Key Physical Results

This repository contains the reproducible Python numerical solvers and multi-panel diagnostic figures for **Topological Weitzenböck Invariant Spinor Transitions (TWIST)**—the topological quantum field-theoretic, discrete spinorial, core-binding, collective-coordinate rotational quantization, and linear spectral stability Effective Field Theory (EFT) architecture for bosonic 3D chiral-frame solitons ($U(x) \in SU(2)$) stabilized in STEMS:

* **Finkelstein–Rubinstein & 5D WZW Fermionic Statistics:** Uses configuration-space homotopy ($\pi_1(\mathcal{C}_{Q=\mathrm{odd}}) \cong \pi_4(SO(3)) \cong \mathbb{Z}_2$) and an explicit homotopy path equivalence between a $2\pi$ spatial core rotation and two-soliton spatial interchange to show that odd-winding topological sectors admit double-valued spinorial wave functionals. Extending the chiral-frame EFT via an auxiliary 5D Wess–Zumino–Witten term on $M_4 = \partial\Omega_5$ with $\pi_5(SU(N_f)) \cong \mathbb{Z}$ ($N_f \ge 3$) yields the topological Berry phase $\Phi_{\mathrm{WZW}} = \pi k Q$, enforcing $\hat{R}(2\pi)\vert{}\psi_{Q=1}\rangle = -\vert{}\psi_{Q=1}\rangle$ and Pauli exclusion $\Psi(x,x) = 0$ for $k = 1$. For three-body fractional defects ($Q = 1/3$), minimal axial-torsion flux networks form unique $120^\circ$ Fermat–Torricelli Y-junction Steiner trees.
* **Discrete Dirac–Kähler Lattice Mapping:** Constructs a discrete Dirac–Kähler operator $D_{\mathrm{DK}} = d - \delta$ on inhomogeneous differential forms $\Phi = \sum_{p=0}^{4}\phi^{(p)}$ across hypercubic $p$-cells ($a \equiv l_{\mathrm{cell}} \approx 2.6914 \times 10^{-35}\,\mathrm{m}$), eliminating Brillouin-zone corner poles via non-degenerate staggered Bloch eigenvalues and reducing the $16$-fold naive lattice fermion doubling down to four minimal left ideals of $\mathcal{C}l(1,3)$.
* **Adkins–Nappi–Witten Collective-Coordinate Spin-1/2 Quantization:** Partitions discrete execution budgets orthogonally ($N_{\mathrm{total}}^2 = N_{\mathrm{hop}}^2 + N_{\mathrm{int}}^2$) to recover $E^2 = (pc)^2 + (m_0 c^2)^2$, and quantizes the collective $SU(2)$ orientation $U(\vec{x},t) = A(t)U_0(\vec{x})A^\dagger(t)$ of the decoupled STEMS soliton ($f_{\mathrm{frame}} \ll E_P$, $R_{\mathrm{sol}} = \hbar c/(e_S f_{\mathrm{frame}}) \gg l_{\mathrm{cell}}$). This yields the exact half-integer rotational spectrum $E_J = M_{\mathrm{ADM}}c^2 + \frac{\hbar^2 J(J+1)}{2\Lambda}$ ($J = 1/2, 3/2, \dots$) directly at sub-Planckian particle scales without Planck-scale boundary subtractions.
* **Coupled Skyrme–Dirac Core Co-Localization:** Solves the coupled radial boundary-value problem for the bound grand-spin $\mathbf{K} = \mathbf{J} + \mathbf{I} = \mathbf{0}$ Dirac zero-mode inside the hedgehog soliton core ($\xi \in [10^{-3}, 18.0]$), verifying $98.97\%$ Bhattacharyya spatial co-localization in the quenched background limit ($\alpha_{\mathrm{br}} = 0$, $\tilde{M} = 1.2$, $\tilde{E}/\tilde{M} = +0.26317$, $\mathcal{V}_{\mathrm{gen}} = 0.99876$) and $96.87\%$ co-localization under full unquenched classical backreaction ($e_S = 5.45$, $\alpha_{\mathrm{br}} = 2.364$, $\tilde{E}/\tilde{M} = -0.02013$, $\mathcal{V}_{\mathrm{gen}} = 0.99672$), remaining within $93.88\%\text{--}99.05\%$ across the supercritical coupling window $\tilde{M} \in [0.8, 2.0]$.
* **Sturm–Liouville Radial Breathing Stability & Single-Generation EFT Scope:** Proves linear dynamical stability via a self-adjoint variational Sturm–Liouville operator whose spectrum is strictly non-negative ($\sigma(\mathcal{L}_{\mathrm{SL}}) = [0, \infty)$), while showing that 1D spherical Bessel cavity overtones ($1 : 2.8539 : 4.4227$) bound the minimal $SU(2)$ chiral-frame EFT to a single fermion generation.

---

## 📂 Repository Structure & Solvers

```text
TWIST-Solvers-and-Figures/
├── Numerical Sturm-Liouville Spectral Solver/
│   ├── run_twist_spectral_solver.py
│   └── TWIST_Spectral_Diagnostics.png
├── Soliton--Spinor Core Co-Localization Solver/
│   ├── soliton_spinor_overlap.py
│   └── TWIST_Spinor_Overlap.png
├── .gitattributes
└── README.md
```

### 1. Numerical Sturm–Liouville Spectral Solver
* **Script:** `Numerical Sturm-Liouville Spectral Solver/run_twist_spectral_solver.py`
* **Method:** Computes the ground-state hedgehog profile $F_0(\xi)$ via 4th-order Lobatto IIIA collocation (`scipy.integrate.solve_bvp`) and diagonalizes the exact variational Sturm–Liouville operator $\mathcal{L}_{\mathrm{SL}}[\eta_n] = \tilde{\lambda}_n \xi^2 \eta_n$ via centered second-order finite differences across multiple outer box radii ($\xi_{\max} \in \{12.0, 18.0, 24.0\}$).
* **Verification Benchmarks:**
  * Confirms zero negative-eigenvalue tachyonic states ($\tilde{\lambda} \ge 0$) with finite-box scaling $\tilde{\lambda}_1(12.0) = 0.1344$, $\tilde{\lambda}_1(18.0) = 0.0614$, and $\tilde{\lambda}_1(24.0) = 0.0348$, converging to the continuum threshold as $(z_{1,D}/\xi_{\max})^2 \to 0^+$ ($z_{1,D} \approx 4.49341$).
  * Verifies the linear-in-$n$ spherical Bessel cavity progression ($1 : 2.8539 : 4.4227$) vs. the Standard Model charged-lepton mass hierarchy ($1 : 206.77 : 3477.15$).
* **Run Command:**
  ```bash
  cd "Numerical Sturm-Liouville Spectral Solver"
  python run_twist_spectral_solver.py
  ```
* **Output Figure:** `TWIST_Spectral_Diagnostics.png` (300 DPI two-panel figure showing $\mathcal{Q}(\xi)$, $\eta_1(\xi)$, and Bessel cavity ratios).

![Sturm-Liouville Spectral Diagnostics](Numerical%20Sturm-Liouville%20Spectral%20Solver/TWIST_Spectral_Diagnostics.png)

---

### 2. Soliton–Spinor Core Co-Localization Solver
* **Script:** `Soliton--Spinor Core Co-Localization Solver/soliton_spinor_overlap.py`
* **Method:** Integrates the coupled Skyrme–Dirac radial boundary-value system for the $K = 0$ bound fermion zero-mode $(g(\xi), f(\xi))$ and backreacted chiral profile $F_{\mathrm{S}}(\xi)$ on $\xi \in [10^{-3}, 18.0]$, evaluating the generalized Derrick virial balance $\mathcal{V}_{\mathrm{gen}} = I_2 / (I_4 + 2\alpha_{\mathrm{br}}E_{\mathrm{kin,D}})$ and Bhattacharyya core overlap $\mathcal{O}_{\mathrm{core}} = \int_0^\infty \sqrt{\rho_{\mathrm{sol}}(\xi)\,\rho_{\mathrm{spin}}(\xi)}\,d\xi$.
* **Verification Benchmarks ($\tilde{M} = 1.2$):**

| Coupling Regime ($\tilde{M} = 1.2$) | Bound Eigenvalue $\tilde{E}/\tilde{M}$ | Generalized Virial $\mathcal{V}_{\mathrm{gen}}$ | Core Overlap $\mathcal{O}_{\mathrm{core}}$ |
| :--- | :---: | :---: | :---: |
| Quenched background ($\alpha_{\mathrm{br}} = 0$) | $+0.26317$ | $0.99876$ | **98.97%** |
| Unquenched ($\alpha_{\mathrm{br}} = 1.0$) | $+0.12512$ | $0.99800$ | **98.62%** |
| Unquenched ($e_S = 5.45$, $\alpha_{\mathrm{br}} = 2.364$) | $-0.02013$ | $0.99672$ | **96.87%** |

* **Run Command:**
  ```bash
  cd "Soliton--Spinor Core Co-Localization Solver"
  python soliton_spinor_overlap.py
  ```
* **Output Figure:** `TWIST_Spinor_Overlap.png` (300 DPI two-panel figure showing radial density co-localization and overlap stability across $\tilde{M} \in [0.7, 2.5]$).

![Soliton-Spinor Core Co-Localization](Soliton--Spinor%20Core%20Co-Localization%20Solver/TWIST_Spinor_Overlap.png)

---

## 📦 Requirements

* Python $\ge 3.8$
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
| **STEMS** | Classical chiral-frame soliton existence, Derrick bypass, and scale decoupling ($f_{\mathrm{frame}} \ll E_P$) | [10.5281/zenodo.24283439](https://doi.org/10.5281/zenodo.24283439) |
| **CAST** | Discrete causal cellular kinematics and Bekenstein–Hawking scale calibration ($l_{\mathrm{cell}}$) | [10.5281/zenodo.24711241](https://doi.org/10.5281/zenodo.24711241) |
| **SCALE** | Wilsonian & Litim-regulated FRG flow generating the infrared plateau $f_{\mathrm{frame}}(\infty) \sim 5\text{--}10\,\mathrm{keV}$ | [10.5281/zenodo.24825564](https://doi.org/10.5281/zenodo.24825564) |
| **TRACE** | Multi-soliton $SU(2)$ singlet correlations and Tsirelson bound saturation across axial-torsion filaments | [10.5281/zenodo.24710204](https://doi.org/10.5281/zenodo.24710204) |
| **GAUGE** | Callan–Witten $U(1)_{\mathrm{em}}$ gauging, point-charge singularity removal, and lepton $g$-factor scaling | [10.5281/zenodo.24942528](https://doi.org/10.5281/zenodo.24942528) |
| **CHORD** | Three-generation charged-lepton mass hierarchy via $SU(3)$ root embeddings and $\mathbb{Z}_3$ WZW holonomy | [10.5281/zenodo.24842183](https://doi.org/10.5281/zenodo.24842183) |

---

## 📖 Citation

If you use or verify this computational solver suite in your research, please cite the TWIST manuscript:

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
