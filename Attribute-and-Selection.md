
# Atom
## Editing Atom Attribute
### Residue Number
`align number a_5w0pNoT506End.PTH1R/1:535 27` Renumber a chain resid
### Atom Name / Coordinates



## Atom Selection
The major reference for atom selection can be found at [Language Manual](http://www.molsoft.com/man/selection.html)
Below I have categorised some useful lines. 

### Secondary Structure
Require assignment of ss in icm object. Note [DSSP Labels](http://www.csb.yale.edu/userguides/databases/dssp/dssp_man.html). 

* `a_/SH` All helices
* `a_/SEH` All sheets and helices
* `a_/S_` All coils
* ` a_/SEH&a_//ca&a_/510:533` All helices ca in region 510 533. These are done through `&`.
### Residues

* terminal residues (like N-terminal, C-terminal, and DNA 5' and 3' termini ) a_/T

# Variable
# Editing Variable Attribute