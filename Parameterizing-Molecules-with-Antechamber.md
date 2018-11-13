### Preparing molecular structures

There are many programs that you can use in order to draw molecular structures. The important thing is to make sure the program can output a file that can easily be converted to .pdb format.

Here is a list of programs that have been used:\
[ChemDraw](http://www.perkinelmer.com/category/chemdraw) (Windows only) \
[MarvinSketch](https://chemaxon.com/products/marvin)

[Openbabel](http://openbabel.org/wiki/Main_Page) is a great tool for converting between formats of coordinate files

Now draw your molecule in the program of your choice. \
NOTE: Depending which software you use (MarvinSketch for example), you may need to select an option which explicitly includes hydrogen atoms or else they won't be output in the saved file. Always visualize the structure when you can! It is also helpful to do some sort of 3D structure optimization if the program has it. This will make the parameterization smoother.

Convert the coordinate file to .pdb format if necessary: \
e.g. `babel molecule.mol molecule.pdb`

Change the residue name to something fitting with 3 characters. The `sed` command in bash is an easy way to do this. For example, I want to give my molecule a residue name of 'MOL'. The residue field in the .pdb output by babel is filled in with 'UNL'. So I'll globally replace that string as follows: \
`sed -i -e 's/UNL/MOL/g' molecule.pdb`

### Parameterization

Use param.sh in order to parameterize with antechamber with subsequent post-processing steps: \
`param.sh -n molecule -c _net-charge_ -r MOL`

Copy MOL.top to MOL.itp. Edit MOL.itp by deleting the [ defaults ], [ atoms ], [ system ] and [ molecules ] sections.These will be defined elsewhere.

Use babel to make a .pdb version of MOL.gro: `babel MOL.gro MOL.pdb`

Copy MOL.itp, MOL.gro and MOL.pdb to LLC_Membranes/top/topologies
