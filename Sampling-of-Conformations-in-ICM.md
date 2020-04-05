ICM provides functions to sample conformations of different molecules from standard biomolecules (proteins, nucleic acids, etc) to generic chemicals. The underlying back-end for these functions are usually the [ICM Monte Carlo method](http://www.molsoft.com/man/icm-commands.html#montecarlo).

# Applications
## Restrained Sampling
We want to set up custom restraints that guide the Monte Carlo sampling of some protein conformations. For example, C-term of a protein is known to be flexible preventing structural elucidation, but we somehow obtained a distance matrix concerning pairwise distance of each of its C-alpha. How to set up restraints to guide Monte Carlo?


## X-link Reaction Diameter
Given a chemical crosslink adduct e.g. [BrEtY-Cys](https://pubs.acs.org/doi/10.1021/cb500311k), we may wonder how close the two chemical moiety should come together in order to admit the crosslink. In other words, we want to estimate the diameter of the reaction sphere. To do so, run a monte carlo with high temperature. In this application, we should not restrict ourselves to torsion scanning, we should also allow sampling of bond lengths.
  


