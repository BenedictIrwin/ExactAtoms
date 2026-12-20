![ExactAtoms](images/hero.png)

# ExactAtoms

**An ongoing project to solve atomic wavefunctions exactly, by reverse engineering them from exact data.**

Near the nucleus, the wavefunction of an atom has a series expansion that Fock found in 1954. It contains powers of the hyperradius R and of ln R, and its coefficients are fixed by the Schrödinger equation. Finding them exactly has been an open problem since then, even for helium. This repository collects working papers that compute these coefficients exactly, atom by atom, and the rules that connect them across atoms.

The method is simple to state. We compute long runs of exact rational and algebraic numbers for the coefficients. [Vitrify Exact Learning](https://arxiv.org/abs/2611.30886) then works backwards from the numbers: it finds the recurrence, differential equation or closed form that produces them, which is checked on terms it was not shown. The structure is found first in the data and then proved where possible. Every statement in the papers says whether it is proved, computed exactly, or checked on exact data.

![Atoms covered](images/atoms.png)

## Papers

These are working papers. Each carries the date of its version and a table of when each main result was first found. The helium to carbon papers include supplementary archives with code and data for use with public Python packages. The [helium guide](atoms/He/README.md) distinguishes exact calculations, rigorous bounds and numerical proposals. Helium III and IV connect repeated Coulomb interactions to the amplitude at the nucleus and the logarithms of the wavefunction.

| | Paper |
|---|---|
| **H** | [Logarithmic towers in the united-atom expansion of the H₂⁺ ground state](atoms/H/irwin_hydrogen_family.pdf) |
| **H⁻** | [The hydrogen anion ground state: exact series and 113 significant figures](atoms/H/irwin_hydrogen_anion_113_figures.pdf) · 18 December 2026 |
| **H** | [The hydrogen atom ground state: the exact series in the two-electron format](atoms/H/irwin_hydrogen_atom_series.pdf) · 20 December 2026 |
| **He** | [Separable Coulomb products and the logarithmic sector of the helium Fock expansion](atoms/He/irwin_helium_fock.pdf) · [code and data](atoms/He/irwin_helium_fock_si.zip) |
| **He I** | [Helium Fock logarithms across symmetry classes and a dilogarithm formula for the singlet](atoms/He/irwin_helium_states.pdf) · [Source, code and data](atoms/He/irwin_helium_states_si.zip) |
| **He II** | [The helium ground state from finite matrices and pointwise error bounds](atoms/He/irwin_helium_ground.pdf) · [Source, code and data](atoms/He/irwin_helium_ground_si.zip) |
| **He III** | [Positive Coulomb returns and four constants for every free helium inverse moment](atoms/He/irwin_helium_returns.pdf) · [Source, code and data](atoms/He/irwin_helium_returns_si.zip) |
| **He IV** | [Triple contact in helium Coulomb iterates](atoms/He/irwin_helium_contacts.pdf) · [Source, code and data](atoms/He/irwin_helium_contacts_si.zip) |
| **He** | [A constructive solution for the helium ground state](atoms/He/irwin_helium_solution.pdf) · [Source and tables of values](atoms/He/irwin_helium_solution_si.zip) |
| **Li** | [The logarithms of the lithium Fock expansion at the nucleus](atoms/Li/irwin_lithium_fock.pdf) · [code and data](atoms/Li/irwin_lithium_fock_si.zip) |
| **Li⁺** | [The lithium cation ground state: exact series and 107 significant figures](atoms/Li/irwin_lithium_cation_107_figures.pdf) · 19 December 2026 |
| **Be** | [The first logarithms of the beryllium Fock expansion at the nucleus](atoms/Be/irwin_beryllium_fock.pdf) · [code and data](atoms/Be/irwin_beryllium_fock_si.zip) |
| **Be²⁺** | [The beryllium dication ground state: exact series and 115 significant figures](atoms/Be/irwin_beryllium_dication_115_figures.pdf) · 20 December 2026 |
| **B** | [The first logarithm of the boron Fock expansion at the nucleus](atoms/B/irwin_boron_fock.pdf) · [code and data](atoms/B/irwin_boron_fock_si.zip) |
| **B³⁺** | [The boron trication ground state: exact series and 115 significant figures](atoms/B/irwin_boron_trication_115_figures.pdf) · 20 December 2026 |
| **C** | [The first logarithm of the carbon Fock expansion at the nucleus](atoms/C/irwin_carbon_fock.pdf) · [code and data](atoms/C/irwin_carbon_fock_si.zip) |
| **N** | [The first logarithm of the nitrogen Fock expansion at the nucleus](atoms/N/irwin_nitrogen_fock.pdf) |
| **O** | [The first logarithm of the oxygen Fock expansion at the nucleus](atoms/O/irwin_oxygen_fock.pdf) |
| **F** | [The first logarithm of the fluorine Fock expansion at the nucleus](atoms/F/irwin_fluorine_fock.pdf) |
| **Ne** | [The first logarithm of the neon Fock expansion at the nucleus](atoms/Ne/irwin_neon_fock.pdf) |
| **General** | [Electron deletion and coupling graphs in the Fock expansions of atoms](general/irwin_atom_chain_fock.pdf) |
| **General** | [General rules for the first logarithms of the Fock expansions of atoms, ions and other Coulomb systems](general/irwin_atoms_general_fock.pdf) |
| **Molecules** | [The helium Fock logarithm in the field of a second atom](molecules/dimer/irwin_helium_dimer_fock.pdf) |
| **Molecules** | [Local Fock expansions at the nuclei of first-row diatomic molecules](molecules/diatomic/irwin_diatomic_fock.pdf) |
| **Exotic** | [The first logarithm of the Fock expansion for positronium complexes: Ps₂, PsH, HePs, LiPs and CPs](exotic/positronium/irwin_positronium_fock.pdf) |

## What connects the atoms

Give every electron its own coupling, λᵢ, in the Hamiltonian. Setting one λ to zero removes that electron, so lithium becomes helium, and helium becomes hydrogen. Removing an electron turns out to be an exact average, so each atom inherits the exact results of the atoms before it. Each term of the expansion is a graph on the electrons, and each atom adds new graphs only from a fixed order onwards.

The original helium paper also follows the energy as a function of 1/Z down to the critical nuclear charge, where the ground state reaches the ionisation threshold. It gives 2400 coefficients of the 1/Z expansion and a Coulomb effective-range equation, fitted to bound states alone, that predicts the resonance below the critical charge and the growth of the coefficients at large order.

The first logarithms of oxygen (R¹⁰ ln R), fluorine (R¹¹ ln R) and neon (R¹² ln R) are now exact as well, each in its own paper. They have the same form as in every lighter atom: no Z² term, the Z term a rational part plus a rational multiple of 1/π, and the Z⁰ term a rational part plus a rational multiple of √3/π.

![Coupling graphs](images/graph_series.png)

The figure below counts, for each atom and ion, how much of the expansion is now known exactly and in what form. It counts terms of the expansion; it is not a share of the wavefunction's norm.

![How much is known](images/coverage.png)

## Links

- **Vitrify Exact Learning:** the method, [arXiv:2611.30886](https://arxiv.org/abs/2611.30886).
- **Vitrify Gems:** exact results found with Exact Learning across physics and mathematics, at [vitrify.ai/gems](https://vitrify.ai/gems).

## Authors

Benedict W. J. Irwin, Alex Mathiasen and Tom Etminan, [Vitrify Labs](https://vitrify.ai), London.

Contact: ben@vitrify.ai
