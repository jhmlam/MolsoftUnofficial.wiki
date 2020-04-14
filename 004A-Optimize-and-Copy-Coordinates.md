ICM provides functions to change coordinates of a wide range of biomolecules and generic chemicals. The underlying back-end for these functions are usually the ICM Monte Carlo, which is default coupled with ICM Minimization. There are also functions that change coordinates without Energy Sampling. Most importantly, it is packaged with heuristics that ensure validity For example, the following is called automatically to assure flat peptide plane.

> [206] OMEGA=    74 reset to 180. for v_5w0pNoT506End3.PTH1R/^A554/omg

# ICM Monte Carlo
[ICM Monte Carlo](http://www.molsoft.com/man/icm-commands.html#montecarlo) operates on discrete combinations of internal coordinates. This reduces the amount of variables to be sampled. Intuitively, from 6N to 6(N-1) assuming a long chain with 6 parameters each edge, usually even less. Each random step is required to change at least 8 variable values following a [restrained multivariate normal](http://molsoft.com/icm/terms.html#term-rs). It is a versatile technique to tunnel through low-energy conformations. 
* There are a lot of hyperparameters to look at. A Recipe Tree is provided to facilitate the choices; they are explained in Parameters.
* It is by default coupled with minimisation. Minimisation could be run as a standalone.
* If not specified, only the best conformation is kept. Therefore, it effectively explores for the global minimum.

## Recipe Tree for parameters
Note it is advisable to reset all of these to default right after performing Monte Carlo, because they are unfortunately global. See below

* System
> * nProc = 4;randomSeed = 2493059372
* Unchanged
> 
* Peptide length - Lengths of residue
> * <10 residues: `mnvisits = 50;mnconf = mnvisits;mncallsMC = 100000`
> * \>10 residues: `mnvisits = 100;mnconf = mnvisits;mncallsMC = 5000000`
* Escape difficulty - Getting stuck could be high or low energy
> * Not-difficult: `visitsAction = "heat";highEnergyAction = "stackjump";temperature = 300;tempCycle = {310.,300.,2.,0.}`
> * Difficult: `visitsAction = "random";highEnergyAction = "random";temperature = 600;tempCycle = {3000.,600.,2.,0.}`

* Defaults - Make sure to reset after performing MC
> `mnvisits = 50;mnconf = mnvisits;mncallsMC = 1000;visitsAction = "heat";highEnergyAction = "stackjump";temperature = 300;tempCycle = {310.,300.,2.,0.}`

## Further Heuristics
ICM can also handle the following scenarios with heuristics.
* Move lighter part of Termini (reverse superimpose)
* * Note local cannot be used with reverse
* Getting all explored local minima

## Debug
* The lower right corner of GUI should display a progress bar with "Monte Carlo".
* If the following table is not printed, there could be good sign that Parameter choices are not correct (e.g. resulting in no acceptance). The most important is the Info line; it summarises the experimental AcceptRatio out of number of steps. Once it turns close to zero, it means we are in a wide minima likely the global.
> > `1     2      3   4     5    6   7    8    9        10        11   12     13    14 `\
> > `DY Visi    600  16   gln  xi3 70   -98   94   -322.04   -324.56   35   4.87 51559 `\
> > `__ __      600  32   ile BPMC ipt  ipt  ipt   -324.56   -290.80   18  65.72 51577 `\
> > `_Y Visi    600  16   gln BPMC qmm  qmt  qmm   -324.56   -323.93   41   3.78 51618 `\
> > `Info> 4 stack conformations saved to def.cnf [3 compressed] `\
> > `Info> nSteps=     74, nTrials=      80, AcceptRatio= 0.92500, `\
> > `Info> BestEnergy=    -6.01, Step     37; nCalls=    2009, eachMcVar =  1.88 `
* The table above could also be the cause of failure as it burdens the display. You can suppress it by mute.
* ICM Minimization thread safety (???)

## Hyperparameters
These parameters can seriously affect the behaviour of Monte Carlo. A recipe tree is provided to help selection.

* Acceptance Ratio
> * [temperature = 300](http://molsoft.com/icm/reals.html#temperature) determines the acceptance ratio in Monte Carlo. Higher temperature increase acceptance ratio. It  affect "heat" action below as "heat" doubles temperature. The temperature can be adjusted by a cosine schedule [tempCycle = {10000.,600.,2.,0.}](http://molsoft.com/icm/reals.html#temperature) e.g. temperature amplitude (10000,600) cosine period is 2 times longer than MC calls, so it guarantee to fall to 600 at the end of the MC.
> > * Suggestion
> > > * Not-difficult escape - `temperature = 300;tempCycle = {310.,300.,2.,0.}`
> > > * Difficult escape - `temperature = 600;tempCycle = {3000.,600.,2.,0.}`

* Iteration
> * [mncallsMC = 1000](http://molsoft.com/icm/integer-shell-variables.html#mncallsMC) determines maximal number of function calls, including minimisation steps (capped by [mncalls=100](http://molsoft.com/icm/integer-shell-variables.html#mncalls)) and random steps (undetermined); mncallsMC is their sum thus would determine the number of random step performed. 
> > * Note that the ICM Monte Carlo oscillates between minimization steps and random steps. The period of oscillation is determined by Actions below, but seldom by mncalls.
> > * Early exits possible, therefore maximum number. 
> > * Suggestion
> > > * <10 residues - mncallsMC = 100000
> > > * \>10 residues - mncallsMC = 5000000

* Discrete Conformer Stacks
> * [mnconf = 50](http://molsoft.com/icm/integer-shell-variables.html#mnconf) determines the maximum number of conformers allowable. After overflow, start replacing conformers with high energy
> > * Suggestion (Advisable not to change it)
> > > * mnconf = mnvisits

> * [vicinity = 15.0](http://molsoft.com/icm/icm-commands.html#compare) determines whether two conformers are considered within the same discrete stack conformation. e.g. a [RMS difference = 3.0](http://molsoft.com/icm/reals.html#vicinity) could be consider no difference for discrete bins of 5.0; both conformers will be placed in the same stack. This parameter is linked to visitsAction.
> > * Suggestion (Advisable not to change it, unless a different comparison method e.g. angstrom rather than default degree is used.)
> > > * vicinity = 15.0

* Scenario Controls
> * Five types are available - "heat","stack-jump","random","cross","exit". They are actions to handle scenarios listed below (visitsAction, rejectAction, highEnergyAction)
> > * "heat" - Double temperature.
> > * "stackjump" - jump to adopt least visited conformation in the stack.
> > * "random" - randomize all free variables according to the mcJump parameter
> > * "exit" - exit the MC procedure
> > * "cross" - ???

> * [visitsAction = "heat"](http://molsoft.com/icm/preference.html#visitsAction) determines action when one discrete stack is overvisited i.e. [mnvisits = 50](http://molsoft.com/icm/integer-shell-variables.html#mnvisits) is reached. Note the stack is updated according to highEnergyAction if all/consecutive consequent visits results in higher energy. If "heat" does not help, it is valid to use "random"; both are heuristics.

> > * Suggestion
> > > * <10 residues - mnvisits = 50
> > > * \>10 residues - mnvisits = 100
> > > * Not-difficult escape - visitsAction = "heat"
> > > * Difficult escape - visitsAction = "random"

> * [highEnergyAction = "stackjump"](http://molsoft.com/icm/preference.html#highEnergyAction) determines action taken when there is no change in stack for consecutive amount of accepted trials ([mnhighEnergy = 50](http://molsoft.com/icm/integer-shell-variables.html#mnhighEnergy)). The trials are accepted because they are downhill (even slightest), but the stack was not replaced as the accepted trials all have higher energy than the existing stack.
> > * Default action is "stackjump" i.e. jump to adopt the least visited conformer in stack in hope that the next random change will allow a better than current conformer such that the stack takes it in, but if the hope is dismissed, it will just waste mncallsMC (e.g. a wide area of high/low energy such that the random move won't escape the area). 
> > * Suggestion
> > > * Not-difficult escape - highEnergyAction = "stackjump"
> > > * Difficult escape - highEnergyAction = "random"

> * [rejectAction = "heat"](http://molsoft.com/icm/preference.html#rejectAction) determines action taken when [mnreject = 10](http://molsoft.com/icm/integer-shell-variables.html#mnreject) consecutive uphill is met. e.g. high energy or temperature too low. Advisable not to change it.

* Amplitude of Random Movements 
> * mcJump 
> * mcShake 
> * [nLocalDeformVar = 10](http://molsoft.com/icm/integer-shell-variables.html#nLocalDeformVar) determines number of phi psi torsion to be changed simultaneously. Note that ICM requires this number and the number of phi psi contained in selection to be \>8.

* Computation Power
> * nProc = 4 ICM seems to detect and use multiple processor in MC. 




## Examples of Application
## Loop Sampling
`loopmodelBG a_PTH1R/531:541 1. no no no ? "orig" : ""`

### Restrained Flexible Sampling
We want to set up custom restraints that guide the Monte Carlo sampling of some protein conformations. For example, C-term of a protein e.g. PTH1R is known to be flexible preventing structural elucidation, but we somehow obtained a distance matrix concerning pairwise distance of each of its C-alpha. How to set up restraints to guide Monte Carlo?

### Restrained Rigid Sampling
Similar to the problem set-up in Restrained Flexible Sampling. Say, now, we have a two-chain protein. In addition to the distance matrix (N*M) between each residue of two chains, we also have accurate conformations of individual chains. How to perform rigid protein-protein docking with restraint from distance matrix? This is an interesting topic well investigated by [Alexander Bonvin](http://www.bonvinlab.org/software/haddock2.2/).

### X-link Reaction Diameter
Given a chemical crosslink adduct e.g. [BrEtY-Cys](https://pubs.acs.org/doi/10.1021/cb500311k), we may wonder how close the two chemical moiety should come together in order to admit the crosslink. In other words, we want to estimate the diameter of the reaction sphere. To do so, run a monte carlo with high temperature. In this application, we should not restrict ourselves to torsion scanning, we should also allow sampling of bond lengths. This can be done by modifying a macro.
`temperature = 10000.0`
`ffMethod = 2` \
`mcShake = 10.0`\
`montecarlo bfactor 100.0 store`
`confGenBG BretyEstimate Index( BretyEstimate selection all ) 100 50.00 1. yes no no yes no yes no "diel=" + 78.5 + " maxener=" + 1000.00`

Notice what is changed from default are `diel = 1.0` (default: 78.5), `maxener = 1000.0` (default: 10.0) and `vicinity = 50.0` (default: 15.0) and `mcShake = 5.0` (default: 2.0). Short comments:


# ICM Minimisation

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
