### Calculating radial distributions with respect to pore centers

Use `rdf.py` to calculate the radial distribution function of components in an HII system with respect to the pore centers. 

In its simplest usage, run:\
`rdf.py -g system.gro -t system.trr -r residue`.

This will tell the script to calculate the average distance of the center of mass of _residue_ from each average pore center.\

Calculating the distance from the _average_ pore center is a big assumption. The pores are actually a lot more `wiggly' and the pore center therefore changes as a function of the z coordinate. Therefore, a `pore spline' is implemented which traces the center of the pore along the z-axis. The radial distribution then becomes a function of z. That is, the radial distance is measured from the solute center of mass to the point on the pore spline at the same z coordinate as the solute. Make `rdf.py' use pore splines with the flag '-spline'. Control the number of points in the spline the `-spts' (or `--spline_pts') flag.

