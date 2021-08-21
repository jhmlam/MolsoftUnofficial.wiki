# Motivation

You are given a CSV file, you want to script with respect to data on this file. How to do it in ICM? Some reasons to motivate this tedious exercise:
* Your client only uses GUI, they want a nice Excel-like layout with one-click output that is Excel-ready. 
* You want to access ICM-exclusive functionality e.g. internal coordinate modelling.
* You are only allowed to code on ICM, because your company cannot take risk in using other software with tricky open source licenses. ICM sessions also come with encryption with password.

So, how to do it?

# Matrix

There are various ways to open this exercise on command lines e.g. open files > organise matrix >  operate on the matrix. After considering the fuss of compatibility on different machines, I will first skip the file opening part and supply it later.

## Organise a Matrix
Assume we have opened the csv by mouse clicks; it displays in an Excel-like format. 

* `open_dir = Path() + "/t.sdf"`
* `read table mol open_dir`


Now, we want to organise this matrix as a ICM Table to facilitate operations on this matrix.

* `add column t 5.*Log(Abs(t.Score),2)+Log(Abs(t.CScore),2) index=3 name="Score2"` : This [adds](http://molsoft.com/icm/icm-commands.html#add-column) a new column called "Score2"
* `sort t.Score reverse`: This [sorts](http://molsoft.com/icm/icm-commands.html#sort) column Score in descending order 
* `rename column t "Max_min_"//"Max_min_" name = "Comment"//"Comment"`: This [rename](http://molsoft.com/icm/icm-commands.html#rename-column-table) column "Max_min" as "Comment"
* 
Note that column name with space e.g. "PTH1R Position" will be renamed as "PTH1R_Position", even though we can still read the space on screen (the Excel-like display). 
* The altered column name space can be checked from the terminal "t." Tab Tab Tab.
* Column name as recognized by ICM syntax below will NOT take in the space nor underscore, it will be t.PTH1RPosition
* A follow-up thread on this behavior. "Max(Min)" is renamed as "Max_min_". 

## Operate on Matrix t

* Data of column A - `t.A`
* Renaming Columns A and B to F and D - `rename column t 'A'//'B' name="F"//"D"`
# IO
## File Opening
Helpful commands to open files of different formats. These can be easily checked/learnt from recording mouse-clicks.
* PDB, OB
* SDF - `read table mol "XXX.sdf"`
* CSV
CSV with header

* ICB
* ICM

## File Saving
Again, these commands depends on machine (Linux/Windows/Mac). I only work out Linux/Windows by mouse-clicks.

`writeProject "D:\\Downloads\\5w0pNoT506_051.icb" no`
