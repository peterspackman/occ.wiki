`occ` uses [CLI11](https://github.com/CLIUtils/CLI11) to parse command line flags, and has corresponding subcommands for each of the following protocols:

- [occ scf](#molecular-scf-calculations)
- [occ pair](#ce-model-pair-energies)
- [occ elat](#latticecohesive-energy-calculations)
- [occ cg](#crystal-growth-energy-calculations)
- [occ isosurface](#molecular-isosurfaces)

## Command Line Options for `occ`

### Help Options
- `-h,--help`: Display a help message with the list of all available options and exit the program.
- `--help-all`: Show help for all subcommands, including options and positional arguments for each.

### Configuration and Execution Options
- `--config [occ_input.toml]`: Read configuration from the specified ini or TOML file to set up the `occ` execution environment. Replace `[occ_input.toml]` with the path to your configuration file. **Note** that if this file exists it will be read, so you may wish to call it something else if you don't intend on having those settings *always* read for your current work.
- `--threads [1]`: Set the number of threads for parallel execution. Default is `1`.
- `--verbosity [2]`: Set the logging verbosity level where `{0=silent,1=minimal,2=normal,3=verbose,4=debug}`. Default is `2`.

#### CLI11 Configuration File Example

```toml
# occ_input.toml
threads = 4 # Number of threads
verbosity = 3 # Verbosity level
```

This `occ_input.toml` file sets `occ` to run with 4 threads and verbosity level 3 (verbose).

## Molecular SCF calculations

Positionals:

    input: Path to the input file containing molecular geometry and other relevant data.
    method_name: Name of the quantum chemistry method to use for the SCF calculation.
    basis_name: Name of the basis set for the SCF calculation.

Options:

* `--geometry-filename`: Path to the file containing molecular geometry. This is required and the same as the `input` option, just useful for input files.
* `--method`: Specify the method name for the calculation.
* `--basis`: Specify the basis set name.
* `--charge`: Define the system net charge.
* `--multiplicity`: Define the system multiplicity.
* `--unrestricted`: Flag to use unrestricted SCF.
* `--dft-grid-*`: Specify DFT integration grid parameters.
* `--df-basis`: Define the basis set for density fitting.
* `--spherical`: Flag to use spherical harmonics for the basis set.
* `--point-charges`: Path to the file listing point charges.
* `--solvent`: Name of the solvent for implicit solvation models.
* `--solvent-file`: Path to the file to write solvent surface information.
* `--xdm`: Use XDM dispersion correction with parameters --xdm-a1 and --xdm-a2.


### Configuration file example for `scf`
Note that these aren't suggested settings, just an example.

```toml
# scf_section.toml
[scf]
input = "molecule.xyz" # or geometry_filename = "molecule.xyz"
method = "B3LYP"
basis = "def2-tzvp"
charge = -1
multiplicity = 2
unrestricted = true
dft_grid_max_angular = 590
dft_grid_min_angular = 50
dft_grid_radial_precision = 1e-5
dft_grid_reduce_light_elements = false
df_basis = "def2-universal-jkfit"
spherical = true
point-charges = "charges.txt"
solvent = "water"
solvent-file = "solvent.surface"
xdm = true
xdm_a1 = 0.500
xdm_a2 = 1.500
```

## CE model pair energies
Content for pair energies...

## Lattice/Cohesive energy calculations
Content for lattice/cohesive energy...

## Crystal Growth energy calculations
Content for crystal growth energy...

## Molecular Isosurfaces
