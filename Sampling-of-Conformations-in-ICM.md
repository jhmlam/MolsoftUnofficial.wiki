ICM provides functions to sample conformations of different molecules from standard biomolecules (proteins, nucleic acids, etc) to generic chemicals. The underlying back-end for these functions are usually the [ICM Monte Carlo method](http://www.molsoft.com/man/icm-commands.html#montecarlo).

# Applications
## Reaction diameter estimate
Given a chemical crosslink adduct e.g. BrEtY-Cys, we may wonder how close the two chemical moiety should come together in order to admit the crosslink. In other words, we want to estimate the diameter of the reaction sphere. To do so, run a monte carlo with high temperature. In this application, we should not restrict ourselves to torsion scanning, we should also allow sampling of bond lengths.
  


