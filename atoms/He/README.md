# Helium

These papers study nonrelativistic helium with an infinitely massive point nucleus in atomic units. The first paper gives the background. The three papers dated 17 December 2026 can be read independently.

| Start here for | Working paper | Supplement |
|---|---|---|
| The singlet Fock expansion, the 1/Z series and critical charge | [Separable Coulomb products and the logarithmic sector of the helium Fock expansion](irwin_helium_fock.pdf) · 10 December 2026 | [Code and data](irwin_helium_fock_si.zip) |
| I · Local logarithms | [Helium Fock logarithms across symmetry classes and a dilogarithm formula for the singlet](irwin_helium_states.pdf) | [Source, code and data](irwin_helium_states_si.zip) |
| II · Energy and wavefunction | [The helium ground state from finite matrices and pointwise error bounds](irwin_helium_ground.pdf) | [Source, code and data](irwin_helium_ground_si.zip) |
| III · Coulomb integrals | [Positive Coulomb returns and four constants for every free helium inverse moment](irwin_helium_returns.pdf) | [Source, code and data](irwin_helium_returns_si.zip) |

## How the results fit together

**I** starts from a local harmonic seed and an energy parameter. It gives the first resonant coefficients across 14 symmetry classes and sums a transformed singlet series in dilogarithms. Several simpler formulas for the individual angular channels are conjectures checked against exact rational data.

**II** selects the physical ground state using square integrability. The finite matrices give a convergent sequence and a uniform bound on the error in the normalized wavefunction. A separate logarithmic trial gives explicit energy and amplitude enclosures. The construction also determines how to recover a regular coefficient left free by the local expansion.

**III** expresses the ground energy through repeated Coulomb interactions. All free inverse moments of the first pair source lie in the rational span of $1,1/\pi,\pi,\log 2$. The three proposed formulas for mixed nuclear and pair terms are numerical identifications. Their independent rigorous intervals are wider than the precision suggested by the formulas.

A finite closed form for the interacting ground energy remains open. Each new supplement includes the manuscript source, a README, `reproduce.py` and an example transcript. The programs use public Python packages. The third supplement recomputes direct numerical quadrature and compares the proposed constants with supplied 9000-bit values.

[All atoms](../../README.md)
