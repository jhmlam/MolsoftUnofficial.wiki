# Useful Tables
Similar to DataFrames in Pandas Python, ICM can iterate on Table objects to facilitate control. Of course, they can be built from scratch assigning Parray,Sarray,Iarray, ... , some macros can avoid the tedious process. Usually, the tables were intended as a calculation of properties, but the structure/data of these tables can be reused in other calculations.

* Pairwise Distances `calc_short_distance_table a_//ca&a_/510:533 5.0` 
> > * Headers: []
> > * This macro calculate all <img src="https://render.githubusercontent.com/render/math?math=C_n^2"> pairwise distances within atom group  
> > * Facilitate assignment of `drestraints` e.g. of a local helix `calc_short_distance_table a_//ca&a_SH/&a_/510:533 5.0` 

* Residue Table `calcResTable Res( a_5w0pNoT506End.PTH1R ) a_NULL./`
