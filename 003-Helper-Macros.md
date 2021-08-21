Before we proceed to the research facilities of ICM, we need to introduce on some useful macros that make life easier.

# Useful Tables
Similar to DataFrames in Pandas Python, ICM can iterate on Table objects to facilitate control. Of course, they can be built from scratch assigning Parray,Sarray,Iarray, ... , some macros can avoid the tedious process. Usually, the tables were intended as a calculation of properties, but the structure/data of these tables can be reused in other calculations.

* Pairwise Distances 
> > `calc_short_distance_table a_//ca&a_/510:533 5.0` 
> > * Headers: [atom1, atom2, dist, res]
> > * This macro calculate all nC2 pairwise distances within atom selection and only record pairs that are within `5.0` angstrom.  
> > * Facilitate assignment of `drestraints` e.g. of a local helix `calc_short_distance_table a_//ca&a_SH/&a_/510:533 5.0` 

* Residue Table `calcResTable Res( a_5w0pNoT506End.PTH1R ) a_NULL./`

* Internal coordinate
> * `s_out = "IC_" + Name( a_ )[1] `
> * `$s_out = Table( v_ & ! V_//V ) `
> * `add column $s_out Count( Nof( $s_out )) name="i" index=1`
> * `group table append $s_out header Replace("#b_Apply (set object a_" + Name( a_ )[1] + ". ; set v_ & ! V_//V "+s_out+".Value[ "+s_out+".i ] )\n#b_Update ("+s_out+".Value[ "+s_out+".i ] = Value( v_ & ! V_//V ))" "#b" "# b") "cursor"`
> * `set property $s_out header`

# Protein Modelling

* Chain Extension by Sequence
> > `delete a_mdl. & a_*.//vt*`
`if(String( aln_1 )=="align" )s_out = "align" `
`if(String( aln_1 )!="align" )s_out = Name( aln_1 alignment )` 
` buildModel1 sp_Q03431_PTH1R_HUMAN a_5w0pNoT506End.b ( no )? Obj( a_5w0pNoT506End.b ) : a_NONE. s_out 100 1 6 1 no no { "" , "" }`
> > * This is an extremely powerful ICM macro. Basically, what it does is that it takes `sp_Q03431_PTH1R_HUMAN` as template sequence, `a_5w0pNoT506End.PTH1R` as template model, `aln_1` as alignment between model the sequence and output a model with padded N- and/or C- terminus extended by an assigned number of residues e.g. (0,5).  
> > * The output model topology is guaranteed valid. We may then optimise the model accordingly. 
> > * It can also pair with other functionalities (e.g. EM density restraints) to extend model one residue per chain at a time. And of course, extended single chain models can be re-assembled and incorporate the rest of the multi-chain model.
> > * Note a few caveats
> > * * All phosphorylations are lost after this step
> > * * Residue number has to be corrected after this step

* Phosphorylation
> > `mutateResidue Res( Res(as_graph) ) & a_A Trim( "sep" , all)`
> > * One of the big kudos of ICM modelling is that it is packaged with all sorts of difficult decoration (peptide/nucleotide/sugar)

* Regularisation
> > * After optimisation under artificial constraints, regularisation is recommended to assure correct ramachandrans (and obviously omega angle). Note that even though the monte carlo of ICM carries regularisation procedure, if no conformation was accepted, then correction would not be saved in the resultant structure.
> > `if no then` 
> > `s_out = "l_info=no\nregul " + String( Mol(as_graph) ) + " '" + "nter" + "' '" + "cooh" + "' " + String( yes ) + " yes\n" `
> > `fixQuotes( s_out ) `
> > `run_bg s_strRes String( Obj( Mol(as_graph) )[1] ) "a_" `
> > `else `
> > `regul Mol(as_graph) "nter" "cooh" yes yes`

* Optimization of Rotamers, Tautomers, Hydrogens
> > * These are useful commands to optimize selected segment of structure
> > `optimizeHisProAsnGlnCys a_/hi*,asn,gln,cys`
> > `optimizeH_zeroOcc rs_opt l_optimize_his l_dyn_prot`
> > `optimizeHeteroTautomer a_H`
> > ``
> > 

# Docking
> > `currentDockProj.S_projects=Unique(Sort(Replace( Name(Sarray( s_out + "/*_gc.map|*.dtb" directory sort simple )) "_gc*" "" )))`
> > `scanMakeHitList project_name obj_file hit_file_name no yes yes 0`