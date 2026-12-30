# GEOPHIRES-X

**Documentation:** [GEOPHIRES-X on GitHub](https://github.com/NatLabRockies/GEOPHIRES-X) | [Documentation site](https://softwareengineerprogrammer.github.io/GEOPHIRES/)

*GEOPHIRES-X is an open-source geothermal techno-economic simulator. It models the reservoir, wellbores, surface plant, and economics of a geothermal project, for electricity, direct-use heat, or combined heat and power, and reports quantities such as net power, levelized cost (LCOE/LCOH), and capital cost.* The scope of this documentation is limited to the [RHEL9](https://natlabrockies.github.io/HPC/RHEL9_upgrade/) CPU nodes on Kestrel, currently accessible through the `kl3` login node.

## Getting Started

GEOPHIRES-X is a pure Python code (NumPy, SciPy, CoolProp, and the SAM economic models). It does not use GPUs or MPI, and each case runs on a single core, typically in seconds. The module provides a self-contained Python 3.12 environment with GEOPHIRES-X 3.21.5 already installed.

```
module use /nopt/nlr/apps/kestrel-cpu/software/geophires-x/modules
module load geophires-x/3.21.5
```

Run one of the shipped examples (use an absolute output path in `/scratch` or `/projects`):

```
mkdir -p /scratch/$USER/geophires && cd /scratch/$USER/geophires
geophires $GEOPHIRES_EXAMPLES/example1.txt /scratch/$USER/geophires/example1.out
```

This writes the text report `example1.out` and a machine-readable `example1.json` next to it. `example1` should report an average net electricity production of 5.39 MW and a breakeven price of 8.82 cents/kWh.

The `geophires` command is a small wrapper around `python3 -m geophires_x.GEOPHIRESv3 <input> <output>` that converts the paths to absolute paths. Reference inputs and outputs for the upstream examples are in `$GEOPHIRES_EXAMPLES`.

The Python API can be used directly:

```python
from geophires_x_client import GeophiresXClient
```

!!! note
	Short runs are fine on the login node, but please run batches of cases, parameter sweeps, or Monte Carlo studies on a compute node through Slurm.

### Example Job Scripts

??? example "Kestrel CPU — several cases in one job"

	```slurm
	#!/bin/bash
	#SBATCH --account=<alloc>
	#SBATCH --partition=standard
	#SBATCH --nodes=1
	#SBATCH --ntasks=1
	#SBATCH --cpus-per-task=1
	#SBATCH --time=01:00:00

	module load geophires-x/3.21.5

	mkdir -p /scratch/$USER/geophires/results
	cd /scratch/$USER/geophires

	# Each case runs serially on one core
	for input in cases/*.txt; do
	    name=$(basename $input .txt)
	    geophires $input results/$name.out
	done
	```

Submit with `sbatch your_script.sh`. Because every case is independent, a large sweep can also be split across several jobs (or a Slurm job array) with each job handling a subset of the input files.

## Adding Python Packages

Do not `pip install` into the shared module. Create a personal virtual environment on top of it instead:

```
module load geophires-x/3.21.5
python3 -m venv /scratch/$USER/geophires_env --system-site-packages
source /scratch/$USER/geophires_env/bin/activate
pip install <your-packages>
```

!!! note
	Do not `pip install geophires-x` into your environment; it would shadow the version provided by the module. Do not use `--system-site-packages` with a conda environment. If you need non-Python dependencies from conda, create the conda environment first and then a venv inside it with `$GEOPHIRES_PYTHON -m venv <env>/pyenv --system-site-packages`, and use `pip` (not `conda install`) for Python packages.

## Supported Versions

| Kestrel |
|:-------:|
| 3.21.5  |

## Advanced

The module is a miniforge-created Python 3.12 prefix with GEOPHIRES-X installed from the upstream `v3.21.5` git tag, following the same pattern as the PyTorch, TensorFlow, and Qiskit modules. The install, its rebuild recipe, and maintainer notes are in
`/nopt/nlr/apps/kestrel-cpu/software/geophires-x/geophires-x-3.21.5-guide.md`.

## Troubleshooting

**`TOUGH2 executable file does not exist in current working directory`**
Inputs that select the TOUGH2 reservoir simulator (`Reservoir Model, 6`, such as upstream examples 6 and 7) need the external TOUGH2 executable, which is not installed on Kestrel. All other reservoir models work. If you have a licensed TOUGH2 binary, place it in the directory you run from.

**`File example.txt not found` when calling `python3 -m geophires_x.GEOPHIRESv3` directly**
GEOPHIRES-X does not reliably resolve relative paths. Pass absolute paths, or use the `geophires` command, which does this for you.

**Results are written to the wrong place**
If no output path is given, the report is written to `HDR.out` in the directory you launch from. Always pass an output file.

## Support

- GEOPHIRES-X home: <https://github.com/NatLabRockies/GEOPHIRES-X>
- Documentation: <https://softwareengineerprogrammer.github.io/GEOPHIRES/>
