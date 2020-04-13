ICM provides functions to sample conformations for a range of molecules from standard biomolecules (proteins, nucleic acids, etc) to generic chemicals. The underlying back-end for these functions are usually the [ICM Monte Carlo method](http://www.molsoft.com/man/icm-commands.html#montecarlo) or in combination with ICM Minimization method.


* Atom Attribute and Selections
* Helper Macros

# Move without Energy Sampling
## Superimpose
[Superimpose by Mouse Clicks](https://www.molsoft.com/gui/protein-superposition.html) 
> * `superimposeSelection Nof(as_graph) > 0 ? Obj( as_graph ) : a_*.  no `
> * `align number a_5w0pNoT506End.PTH1R/1:535 27` Renumber a chain resid

## Copy Conformation
* Build Quick Model with the C-tail by Homology
* Homology > Make Multiple Sequence Alignment. (3 sequence: A long one containing all the parts, a short one containing model 1 for part 1 model2 for part 2)
* Highlight on MSA result for the meeting point e.g. 2-3 residue. Right click Superimpose in MSA panel. Thread through tether.
* Twist to ensure no collision
* Bonus: Impose distance restraint in selected places, energy sample the terminus

# ICM Monte Carlo
We may ask how ICM Monte Carlo differs from what is done in other software package. 

## Parameters
There are a few very important parameters to consider

* Temperature determines the acceptance ratio in Monte Carlo.

* Iteration
> * [mncallsMC = 1000](http://molsoft.com/icm/integer-shell-variables.html#mncallsMC) determines maximal number of function calls, including minimisation steps (capped by [mncalls=100](http://molsoft.com/icm/integer-shell-variables.html#mncalls)) and random steps (undetermined); mncallsMC is their sum thus would determine the number of random step performed. 
> > * Note that the ICM Monte Carlo oscillates between minimization steps and random steps. The period of oscillation is determined by Actions below, but seldom by mncalls.
> > * Early exits possible, therefore maximum number. 
> > * Suggested amount
> > > * 1-2 residues - mncallsMC = 10000
> > > * 3-4 residues - mncallsMC = 100000
> > > * 15-20 residues - mncallsMC = 5000000

* Discrete Conformer Stacks
> * [mnconf = 50](http://molsoft.com/icm/integer-shell-variables.html#mnconf) determines the maximum number of conformers allowable. After overflow, start replacing conformers with high energy
> > * Suggested amount (Always)
> > > * mnconf = mnvisits

> * [vicinity = 15.0](http://molsoft.com/icm/icm-commands.html#compare) determines whether two conformers are considered within the same discrete stack conformation. e.g. a [RMS difference = 3.0](http://molsoft.com/icm/reals.html#vicinity) could be consider no difference for discrete bins of 5.0; both conformers will be placed in the same stack. This parameter is linked to visitsAction.
> > * Suggested amount. Advisable not to change it 
> > > * vicinity = 15.0

* Actions
> * Five types are available - "heat","stack-jump","random","cross","exit"
> > * "heat" - Double the simulation temperature
> > * "stackjump" - jump to the conformation of the least visited slot in the stack.
> > * "random" - randomize all free variables according to the mcJump parameter
> > * "exit" - exit the MC procedure
> > * "cross" - ???
> * [visitsAction](http://molsoft.com/icm/preference.html#visitsAction) determines action when one discrete stack is overvisited i.e. [mnvisits = 50](http://molsoft.com/icm/integer-shell-variables.html#mnvisits) is reached; you may consider a larger mnvisits as number of variable grows e.g. MC on a long peptide chain may require mnvisits > 300.
> * [highEnergyAction](http://molsoft.com/icm/preference.html#highEnergyAction)

* mcJump mcShake


A recipe
* Large movement expected: High temperature, vicinity, mcShake
* Small movement
* Difficult escape: randomise


## Restrained Flexible Sampling
We want to set up custom restraints that guide the Monte Carlo sampling of some protein conformations. For example, C-term of a protein e.g. PTH1R is known to be flexible preventing structural elucidation, but we somehow obtained a distance matrix concerning pairwise distance of each of its C-alpha. How to set up restraints to guide Monte Carlo?

## Restrained Rigid Sampling
Similar to the problem set-up in Restrained Flexible Sampling. Say, now, we have a two-chain protein. In addition to the distance matrix (N*M) between each residue of two chains, we also have accurate conformations of individual chains. How to perform rigid protein-protein docking with restraint from distance matrix? This is an interesting topic well investigated by [Alexander Bonvin](http://www.bonvinlab.org/software/haddock2.2/).

## X-link Reaction Diameter
Given a chemical crosslink adduct e.g. [BrEtY-Cys](https://pubs.acs.org/doi/10.1021/cb500311k), we may wonder how close the two chemical moiety should come together in order to admit the crosslink. In other words, we want to estimate the diameter of the reaction sphere. To do so, run a monte carlo with high temperature. In this application, we should not restrict ourselves to torsion scanning, we should also allow sampling of bond lengths. This can be done by modifying a macro.
`temperature = 10000.0`
`ffMethod = 2` \
`mcShake = 10.0`\
`montecarlo bfactor 100.0 store`
`confGenBG BretyEstimate Index( BretyEstimate selection all ) 100 50.00 1. yes no no yes no yes no "diel=" + 78.5 + " maxener=" + 1000.00`

Notice what is changed from default are `diel = 1.0` (default: 78.5), `maxener = 1000.0` (default: 10.0) and `vicinity = 50.0` (default: 15.0) and `mcShake = 5.0` (default: 2.0). Short comments:

> Vicinity
> reducing vicinity below some level will typically not produce any new conformers.
> maximum angular root-mean-square deviation per variable (degrees) or cartesian root-mean-square deviation per atom (Angstroms) when two structures are still considered belonging to the same conformational family in conformational stack manipulations. The type of comparison is defined by the compare command. Examples:
>
> compare a_//ca,c,n  # compare by Cartesian RMSD 
> vicinity = 3.0      # conf. are similar if RMSD< 3 A 
> 
> compare v_//phi,psi # compare by angular RMSD 
> vicinity = 40.0     # conf. are similar if aRMSD < 40 deg 
>Default (15.0) . Do not forget to set it to a lower value if Cartesian RMSD is compared.
