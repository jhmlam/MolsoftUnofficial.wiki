
# Chemical Table
* List of possible properties can be viewed by mouse click `Chemistry > Calculate Properties`
* `add column chem function="MolLogS(mol)" index=3 name="molLogS" append format="%.2f" `: calculate properties

# Hydrogen and Charge Groups
Some chemical moiety could carry questionable charge group (e.g. is there a hydrogen on phosphate?). Building of these hydrogen should be inspected with careful SAR analysis. Hydrogens can be built systematically by altering pH

> * if( 3 == 1 ) then 
> * elseif ( 3 == 2 ) then 
> * modify chem.mol delete charge 
> * else 
> * set charge formal auto chem.mol 9.00 
> * endif

## Suggested SDF processing protocol
Many properties should be pre-calculated and inspected if necessary.

## Patches