# Calculating lattice energies using `occ elat`

This program calculates lattice energies using direct summation i.e.

$$E_\text{latt} = \frac{1}{2} \sum_{AB} E_{AB}$$

 out to some maximum distance criteria. This summation is performed in shells based on the `--radius-increment` flag (default 3.8 Angstroms) until convergence is achieved i.e. for step $n$:
 
$$|E_\text{latt}(n) - E_\text{latt}(n - 1)| < 1\ \text{kJ/mol}$$

Before performing the lattice energy calculation, the program also calculates appropriate monomer wavefunctions, which are then rotated/translated to the correct geometry for each dimer interaction energy.