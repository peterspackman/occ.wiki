# Calculating lattice energies using `occ-elat`

**Note**: the `occ-elat` program is *not* built by default/as part of the `all` target, so you may need to run e.g. `ninja occ-elat`

This program calculates lattice energies using direct summation i.e. $E_\text{latt} = \frac{1}{2} \sum_i E_\{dimer}(i)$ out to some maximum distance criteria. This summation is performed in shells based on the `--radius-increment` flag (default 3.8 Angstroms) until convergence is achieved (i.e. for step $n$ $|E_\text{latt}(n) - E_\text{latt}(n - 1)| < 1\ \text{kJ/mol}$.

Before performing the lattice energy calculation, the program also calculates appropriate monomer wavefunctions, which are then rotated/translated to the correct geometry for each dimer interaction energy.

```
Usage: occ-elat [OPTIONS] input

Positionals:
  input TEXT REQUIRED         input CIF

Options:
  -h,--help                   Print this help message and exit
  -t,--threads INT            number of threads
  -r,--radius FLOAT           maximum radius (Angstroms) for neighbours
  --radius-increment FLOAT    step size (Angstroms) direct space summation
  -m,--model TEXT             CE model
  -v,--verbosity TEXT         logging verbosity
  -w,--wolf                   accelerate convergence using Wolf sum
```

The `occ-elat` program has several flags, but generally only the `input`, `--threads`, `--radius` and `--model` flags are important for most users.

- `--threads` should be set as high as you want to parallelise the program, generall up to however many cores (not hyperthreads) you have on your CPU.
- `--radius` specifies the maximum (nearest atom-atom distance) separation for molecular pairs that the program will proceed to. If convergence is achieved before this distance then the program will exit early.
- `--model` The energy model to use for the interaction energies e.g. `ce-b3lyp` or `ce-hf`.