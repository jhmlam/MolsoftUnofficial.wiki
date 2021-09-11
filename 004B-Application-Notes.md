The section contains use typical applications.

# Optimization

### Loop Modelling
Say, your client brought you a PDB with poor protein health e.g. with some dubious cis-peptide bonds and 2 angstrom C-C bonds. How to fix it? Further, the protein was shown elsewhere to adopt multiple conformation in some loops. How to sample them? Four suggestions
* Send an email to your client
> They should have extensive protocol like PHENIX to [regularise](http://www.phenix-online.org/documentation/reference/geometry_minimization.html)their structure according to the density.
* Sample Loop Conformation with Monte Carlo
> `loopmodelBG a_PTH1R/531:541 1.043 no no no ? "orig" : ""`
> * This can also be used to minimize and sample loop conformations; results are stored as stack. Refer to tutorial here for [mouse click (keyword: cis/trans)](https://www.molsoft.com/gui/tut3.html).
> * Trivia
> > * Depending on the length of loop (llength), the process can take hours to complete. e.g. 10 residues 7 hours. It follows the equation `mncallsMC =  50000+2000*Integer(1.043*Power(2,llength)+1)`
> > * This particular script does not seem to work when unnatural amino acids are present. Look at the macro. How to make it work?

* Enumerate Conformation Letters
> * You may also want to produce rough models simply based on conformation letters. 
> `s_out = "" `
> `s_out+=" db " `
> `s_out+=" embed " `
> `shakeLoop as_graph s_out no `

* Regularise into standard 
> * [Commands](http://www.molsoft.com/man/O-R.html#regularization)
> * Well, if you are sure that the 2 angstrom C-C bonds are incorrect, simply regularise the bonds to standard distances. Because, ICM works on internal coordinates, the minimization with regular standards will work out beautifully (up to [PDB standard](https://validate-rcsb-2.wwpdb.org/)).

### Flexible Protein Docking
We want to set up custom restraints that guide the Monte Carlo sampling of some protein conformations. For example, C-term of a protein e.g. PTH1R is known to be flexible preventing structural elucidation, but we somehow obtained a distance matrix concerning pairwise distance of each of its C-alpha. How to set up restraints to guide Monte Carlo?

### Rigid Protein Docking
Similar to the problem set-up in Restrained Flexible Sampling. Say, now, we have a two-chain protein. In addition to the distance matrix (N*M) between each residue of two chains, we also have accurate conformations of individual chains. How to perform rigid protein-protein docking with restraint from distance matrix? This is an interesting topic well investigated by [Alexander Bonvin](http://www.bonvinlab.org/software/haddock2.2/) in his HADDOCK program. Two variations
> * Known Restraints
> * Unknown Restraints
> > * [FFT Protein Protein Rigid Docking in ICM](https://www.molsoft.com/gui/protein-protein-docking-tutorial.html)


### X-link Reaction Diameter [Currently not working!]
Given a chemical crosslink adduct e.g. [BrEtY-Cys](https://pubs.acs.org/doi/10.1021/cb500311k), we may wonder how close the two chemical moiety should come together in order to admit the crosslink. In other words, we want to estimate the diameter of the reaction sphere. To do so, run a monte carlo with high temperature. In this application, we should not restrict ourselves to torsion scanning, we should also allow sampling of bond lengths. This can be done by modifying a macro.
`temperature = 10000.0`
`ffMethod = 2` \
`mcShake = 10.0`\
`montecarlo bfactor 100.0 store`
`confGenBG BretyEstimate Index( BretyEstimate selection all ) 100 50.00 1. yes no no yes no yes no "diel=" + 78.5 + " maxener=" + 1000.00`

Notice what is changed from default are `diel = 1.0` (default: 78.5), `maxener = 1000.0` (default: 10.0) and `vicinity = 50.0` (default: 15.0) and `mcShake = 5.0` (default: 2.0). Short comments:


### Regularisation
After optimisation under artificial constraints, regularisation is recommended to assure correct ramachandrans (and obviously omega angle). Note that even though the monte carlo of ICM carries regularisation procedure, if no conformation was accepted, then correction would not be saved in the resultant structure.
`if no then` 
`s_out = "l_info=no\nregul " + String( Mol(as_graph) ) + " '" + "nter" + "' '" + "cooh" + "' " + String( yes ) + " yes\n" `
`fixQuotes( s_out ) `
`run_bg s_strRes String( Obj( Mol(as_graph) )[1] ) "a_" `
`else `
`regul Mol(as_graph) "nter" "cooh" yes yes`