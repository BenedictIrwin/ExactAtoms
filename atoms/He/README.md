# Helium

These papers study nonrelativistic helium with an infinitely massive point nucleus in atomic units. The first paper gives the background. Papers I–IV are dated 17 December 2026. Paper IV uses two bounds from III.

| Start here for | Working paper | Supplement |
|---|---|---|
| The singlet Fock expansion, the 1/Z series and critical charge | [Separable Coulomb products and the logarithmic sector of the helium Fock expansion](irwin_helium_fock.pdf) · 10 December 2026 | [Code and data](irwin_helium_fock_si.zip) |
| I · Local logarithms | [Helium Fock logarithms across symmetry classes and a dilogarithm formula for the singlet](irwin_helium_states.pdf) | [Source, code and data](irwin_helium_states_si.zip) |
| II · Energy and wavefunction | [The helium ground state from finite matrices and pointwise error bounds](irwin_helium_ground.pdf) | [Source, code and data](irwin_helium_ground_si.zip) |
| III · Coulomb integrals | [Positive Coulomb returns and four constants for every free helium inverse moment](irwin_helium_returns.pdf) | [Source, code and data](irwin_helium_returns_si.zip) |
| IV · Triple contact | [Triple contact in helium Coulomb iterates](irwin_helium_contacts.pdf) | [Source, code and data](irwin_helium_contacts_si.zip) |
| The energy to 114 figures, with the exact series | [The helium ground state: exact series and 114 significant figures](irwin_helium_114_figures.pdf) · 18 December 2026 · 3 pages | |
| The whole calculation in one manuscript | [A constructive solution for the helium ground state](irwin_helium_solution.pdf) · 17 December 2026, revised 18 December 2026 · 138 pages | [Source and tables of values](irwin_helium_solution_si.zip) |

## How the results fit together

**I** starts from a local harmonic seed and an energy parameter. It gives the first resonant coefficients across 14 symmetry classes and sums a transformed singlet series in dilogarithms. Several simpler formulas for the individual angular channels are conjectures checked against exact rational data.

**II** selects the physical ground state using square integrability. The finite matrices give a convergent sequence and a uniform bound on the error in the normalized wavefunction. A separate logarithmic trial gives explicit energy and amplitude enclosures. The construction also determines how to recover a regular coefficient left free by the local expansion.

**III** expresses the ground energy through repeated Coulomb interactions. All free inverse moments of the first pair source lie in the rational span of $1,1/\pi,\pi,\log 2$. The three proposed formulas for mixed nuclear and pair terms are numerical identifications. Their independent rigorous intervals are wider than the precision suggested by the formulas.

**IV** computes the second Coulomb iterate with both electrons at the nucleus and the resulting logarithm in the fourth iterate. It gives a finite formula for any number of consecutive pair interactions. For the mixed cubic integral in III, the paper proves the proposed simplification of its spherical part. The corresponding formula for higher angular momenta remains open.

**A constructive solution for the helium ground state**, by Benedict W. J. Irwin, is the long manuscript from which II and III were drawn. It keeps the full derivations and adds the material held back from them. For the energy series $1=\sum_n c_nz^n$ with $E_0=-1/z^2$ it evaluates the third return $M_3$, with three nuclear interactions on one electron, and identifies $\pi M_3$ through weight five with explicit constants at eighth roots of unity. That identification comes from integer-relation searches on a 9000-bit evaluation and is not proved. The manuscript also contains the equal-shell sums, the elliptic and hypergeometric reductions of the terms with nuclear interactions on both electrons, and an energy interval of width $1.705\times10^{-24}$ hartree whose lower bound uses a spectral separator from an earlier calculation. The revision of 18 December proves that every free inverse moment lies in the span of $1,1/\pi,\pi,\log2$, writes in the proved $s$-wave cubic return, and joins the exact series of the 114-figure paper to the inverse moments. Its free pair element is their generating function at $s=5/16$, whose $s$-wave part is closed in $\pi$, $\sqrt5\,\operatorname{atanh}(\sqrt5/4)$ and $\sqrt6\arctan(\sqrt6/4)$. A later revision the same day proves closed generating functions for the $\pi$ and $\log2$ parts of all the moments. At $s=5/16$ the $\pi$ part needs $\sqrt{15}\operatorname{atanh}(\sqrt{15}/9)$ and Clausen values at $\pi/2\pm\arccos(11/16)$. The $\log2$ part needs $\sqrt6$, the angles $\arcsin\sqrt{5/32}$ and $\arctan(2\sqrt{10}/9)$, and one weight-two integral. The rational and $1/\pi$ parts remain open. Its archive holds the TeX source and the tables of values without the programs.

**The helium ground state: exact series and 114 significant figures** puts the energy and wavefunction series on its first page with the value $E=-2.90372437703411959831115924519440444669692531111729033904234688509695077098317039299460407414986799661231707818546$ hartree. Two-sided bounds from the full residual of a 2,480,481-function trial fix all 114 figures, with an interval narrower than $1.091\times10^{-114}$ hartree and a wavefunction error below $1.72\times10^{-57}$ in $L^2$. The trial starts from a calculation with A. L. Baskerville's FLAKE. An appendix gives the method and the searches for a closed form in the digits, which found none.

A finite closed form for the interacting ground energy remains open. Each supplement to I–IV includes the manuscript source, a README, `reproduce.py` and an example transcript. The programs use public Python packages. Supplement III compares proposed constants with supplied 9000-bit values. Supplement IV checks the first twelve pair contacts by two independent calculations.

[All atoms](../../README.md)
