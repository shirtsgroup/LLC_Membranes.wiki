One can cross-link a configuration using `xlink.py`. 

`xlink.py` is used to perform a free-radical initiated polymerization. The mechanism is shown as follows:

![](LLC_Membranes/Ben_Manuscripts/structure_paper/figures/2DSAXS_axes.png)

At minimum, one can run the following command on a system built with NaGA3C11 monomers  
`xlink.py -i initial.gro`

I often use the following configuration:
`xlink.py -i initial.gro -rad_percent 20 -rad_frac_term 0 -p 0.1` 

