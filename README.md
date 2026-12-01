\# Topological Weitzenböck Invariant Spinor Transitions (TWIST) — Spectral \& Spinor Verification Suite



\[!\[DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24312414.svg)](https://doi.org/10.5281/zenodo.24312414)

\[!\[License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

\[!\[Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)



Official computational verification suite, Sturm–Liouville radial breathing-mode solver, and spectral diagnostic codebase for the preprint:



> \*\*Topological Weitzenböck Invariant Spinor Transitions (TWIST): Collective-Coordinate Spin-1/2 Quantization, Discrete Dirac-Kähler Lattice Mapping, and Spectral Stability\*\*  

> Author: Dev S. Patel (November 2026)  

> DOI: \[10.5281/zenodo.24312414](https://doi.org/10.5281/zenodo.24312414)



\---



\## 🔭 Overview \& Key Physical Results



This repository contains the numerical verification code and multi-panel spectral diagnostic figures for \*\*Topological Weitzenböck Invariant Spinor Transitions (TWIST)\*\*—the topological quantum field-theoretic, discrete spinorial, collective-coordinate rotational quantization, and linear spectral stability Effective Field Theory (EFT) architecture for bosonic 3D chiral-frame solitons ($U(x) \\in SU(2)$) stabilized in STEMS:



\* \*\*Finkelstein–Rubinstein \& 5D WZW Fermionic Statistics:\*\* Uses configuration-space homotopy $\\pi\_1(\\mathcal{C}\_{Q=\\mathrm{odd}}) \\cong \\pi\_4(SO(3)) \\cong \\mathbb{Z}\_2$ and an explicit homotopy equivalence between a $2\\pi$ spatial core rotation and two-soliton exchange to establish double-valued spinorial wave functionals. Extending the chiral-frame EFT via an auxiliary 5D Wess–Zumino–Witten term on $M\_4 = \\partial\\Omega\_5$ with $\\pi\_5(SU(N\_f)) \\cong \\mathbb{Z}$ ($N\_f \\ge 3$) yields the topological Berry phase $\\Phi\_{\\mathrm{WZW}} = \\pi k Q$, enforcing $\\hat{R}(2\\pi)|\\psi\_{Q=1}\\rangle = -|\\psi\_{Q=1}\\rangle$ and Pauli exclusion $\\Psi(x,x) = 0$ for $k = 1$, while three-body $Q = 1/3$ fractional defects form unique $120^\\circ$ Fermat–Torricelli Y-junction Steiner trees.

\* \*\*Discrete Dirac–Kähler Lattice Mapping:\*\* Constructs a discrete Dirac–Kähler operator $D\_{\\mathrm{DK}} = d - \\delta$ on inhomogeneous differential forms $\\Phi = \\sum\_{p=0}^4 \\phi^{(p)}$ across hypercubic $p$-cells, eliminating Brillouin-zone corner poles and reducing the 16 naive lattice fermion doublers down to four minimal left-ideal Dirac tastes in $\\mathrm{Cl}(1,3)$.

\* \*\*Adkins–Nappi–Witten Collective-Coordinate Spin-1/2 Quantization:\*\* Partitions discrete execution budgets orthogonally ($N\_{\\mathrm{total}}^2 = N\_{\\mathrm{hop}}^2 + N\_{\\mathrm{int}}^2$) to recover $E^2 = (pc)^2 + (m\_0 c^2)^2$, and quantizes the collective $SU(2)$ isorotation $U(x,t) = A(t) U\_0(x) A^\\dagger(t)$ of the decoupled sub-Planckian STEMS soliton ($f\_{\\mathrm{frame}} \\ll E\_P$, $R\_{\\mathrm{sol}} = \\hbar c / (e\_S f\_{\\mathrm{frame}}) \\gg l\_{\\mathrm{cell}}$). This yields the exact half-integer rotational spectrum $E\_J = M\_{\\mathrm{ADM}} c^2 + \\frac{\\hbar^2 J(J+1)}{2\\Lambda}$ for $J = 1/2, 3/2, \\dots$ without Planck-scale boundary subtractions.

\* \*\*Sturm–Liouville Stability \& Single-Generation EFT Scope:\*\* Proves linear radial breathing stability via a self-adjoint Sturm–Liouville operator with strictly non-negative scattering spectrum $\\sigma(\\mathcal{L}\_{\\mathrm{SL}}) = \[0, \\infty)$ and finite-box Dirichlet scaling $\\tilde{\\lambda}\_1(\\xi\_{\\max}) \\approx (z\_{1,D}/\\xi\_{\\max})^2 > 0$, while demonstrating that 1D spherical Bessel cavity overtones (`1 : 2.8539 : 4.4227` vs. Standard Model leptons `1 : 206.77 : 3477.15`) bound the minimal $SU(2)$ EFT to a single fermion generation.



\---



\## ⚙️ Solver Architecture \& Numerical Diagnostics



\* \*\*Function:\*\* Solves the background radial chiral-frame BVP and constructs the self-adjoint Sturm–Liouville effective potential $\\mathcal{Q}(\\xi)$ and fundamental radial breathing eigenmode $\\eta\_1(\\xi)$ over dimensionless radial coordinate $\\xi = r / \\sqrt{\\alpha\_4}$ using finite-difference eigenvalue discretization (`scipy.linalg.eigh`) alongside spherical Bessel root benchmarking (`scipy.special.jn\_zeros`).

\* \*\*Verification:\*\* Confirms the absence of tachyonic radial instabilities ($\\tilde{\\lambda}\_1 > 0$) across all finite box radii, recovering $\\tilde{\\lambda}\_1 \\approx 0.1349$ at $\\xi\_{\\max} = 12.0$ (matching the asymptotic Dirichlet Bessel value $(z\_{1,D}/12.0)^2 \\approx 0.1345$) and verifying the linear-in-$n$ Bessel cavity overtone scaling (`1 : 2.8539 : 4.4227`).

\* \*\*Outputs:\*\*

&#x20; \* `TWIST\_Spectral\_Diagnostics.png` (High-resolution 300 DPI 2-panel diagnostic figure: (a) Sturm–Liouville effective potential $\\mathcal{Q}(\\xi)$ and fundamental breathing mode $\\eta\_1(\\xi)$, and (b) 1D spherical Bessel cavity overtone hierarchy vs. the empirical Standard Model charged-lepton mass hierarchy).



\---



\## 📦 Requirements



\* Python ≥ 3.8

\* `numpy >= 1.24.0`

\* `scipy >= 1.10.0`

\* `matplotlib >= 3.7.0`



Install all dependencies via `pip`:



```bash

pip install numpy scipy matplotlib

```



\---



\## 📜 Citation



If you use or verify this computational solver in your research, please cite the TWIST manuscript:



```bibtex

@article{patel2026twist,

&#x20; title   = {Topological Weitzenb{\\"o}ck Invariant Spinor Transitions (TWIST): Collective-Coordinate Spin-1/2 Quantization, Discrete Dirac-K{\\"a}hler Lattice Mapping, and Spectral Stability},

&#x20; author  = {Patel, Dev S.},

&#x20; year    = {2026},

&#x20; month   = {nov},

&#x20; doi     = {10.5281/zenodo.24312414},

&#x20; url     = {\[https://doi.org/10.5281/zenodo.24312414](https://doi.org/10.5281/zenodo.24312414)}

}

```



\---



\## 📄 License



This project is open-source and distributed under the \[MIT License](LICENSE).

