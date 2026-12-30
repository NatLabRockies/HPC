# GEOPHIRES-X

**Documentation:** [GEOPHIRES-X on GitHub](https://github.com/NatLabRockies/GEOPHIRES-X) | [Documentation site](https://softwareengineerprogrammer.github.io/GEOPHIRES/)

*GEOPHIRES-X is an open-source geothermal techno-economic simulator. It models the reservoir, wellbores, surface plant, and economics of a geothermal project, for electricity, direct-use heat, or combined heat and power, and reports quantities such as net power, levelized cost (LCOE/LCOH), and capital cost.* The scope of this documentation is limited to the [RHEL9](https://natlabrockies.github.io/HPC/RHEL9_upgrade/) CPU nodes on Kestrel, currently accessible through the `kl3` login node.

## Getting Started

GEOPHIRES-X is a pure Python code (NumPy, SciPy, CoolProp, and the SAM economic models). It does not use GPUs or MPI, and each case is a serial run that typically finishes in seconds (NumPy may use a few BLAS threads; set `OMP_NUM_THREADS=1` to restrict a run to one core). The module provides a self-contained Python 3.12 environment with GEOPHIRES-X 3.21.5 already installed.

```
module use /nopt/nlr/apps/kestrel-cpu/software/geophires-x/modules
module load geophires-x/3.21.5
```

Run one of the shipped examples (write output to `/scratch` or `/projects`):

```
mkdir -p /scratch/$USER/geophires && cd /scratch/$USER/geophires
python3 -m geophires_x $GEOPHIRES_EXAMPLES/example1.txt /scratch/$USER/geophires/example1.out
```

This writes the text report `example1.out` and a machine-readable `example1.json` next to it. `example1` should report an average net electricity production of 5.39 MW and a breakeven price of 8.82 cents/kWh.

`python3 -m geophires_x <input> [output]` is GEOPHIRES-X's command-line interface; `geophires` is provided as a shortcut for the same command. Reference inputs and outputs for the upstream examples are in `$GEOPHIRES_EXAMPLES`.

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

	# Cases run one after another on a single core
	for input in cases/*.txt; do
	    name=$(basename $input .txt)
	    python3 -m geophires_x $input results/$name.out
	done
	```

Submit with `sbatch your_script.sh`.

### Parameter sweeps (job arrays)

Every case is independent, so a sweep runs best as a Slurm job array with one case per array task. Put one input file per case in a `cases/` directory next to the script:

??? example "Kestrel CPU — job array, one case per task"

	```slurm
	#!/bin/bash
	#SBATCH --account=<alloc>
	#SBATCH --partition=standard
	#SBATCH --nodes=1
	#SBATCH --ntasks=1
	#SBATCH --cpus-per-task=1
	#SBATCH --time=00:30:00
	#SBATCH --array=0-99%20
	#SBATCH --output=%x-%A_%a.out

	module use /nopt/nlr/apps/kestrel-cpu/software/geophires-x/modules
	module load geophires-x/3.21.5
	export OMP_NUM_THREADS=1

	# One array task per input file in cases/
	mapfile -t cases < <(ls cases/*.txt)
	input=${cases[$SLURM_ARRAY_TASK_ID]}
	name=$(basename "$input" .txt)

	mkdir -p results
	python3 -m geophires_x "$input" "results/$name.out"
	```

Submit with `sbatch your_script.sh`. Each task writes `results/<name>.out` and `results/<name>.json`.

!!! note
	Set `--array=0-<N-1>` to match the number of input files (`ls cases/*.txt | wc -l`). The `%20` limits how many tasks run at once; adjust or remove it as needed. Give each case its own output file, otherwise runs overwrite each other.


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

**Results are written to the wrong place**
If no output path is given, the report is written to `HDR.out` (and `HDR.json`) in the directory you launch from, overwriting any previous run. Pass an output file for each case.

## Support

- GEOPHIRES-X home: <https://github.com/NatLabRockies/GEOPHIRES-X>
- Documentation: <https://softwareengineerprogrammer.github.io/GEOPHIRES/>
