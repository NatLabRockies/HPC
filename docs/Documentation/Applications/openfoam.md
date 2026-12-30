# OpenFOAM

## OpenFOAM Installation 

### Building OpenFOAM with cray-mpich and gcc 

Instructions for installing OpenFOAM are available [here](https://openfoam.org/download/source/).

In the instructions, you will be cloning the OpenFOAM folder which we will refer to as `$OPENFOAM`.

In order to build OpenFOAM with cray-mpich, two files need to be edited.

1. `$OPENFOAM/etc/bashrc`

    In this file, the variable `WM_MPLIB` will be defined as `MPICH`. 
    Search for the line where the variable is exported and replace it with 

    ```
    export WM_MPLIB=MPICH
    ```

1. `$OPENFOAM/etc/config.sh/mpi`

    This file defines where mpich is defined on the system. 
    You will search for the mpich definition block and replace it with 

    ```bash
    export MPI_ARCH_PATH=/opt/cray/pe/mpich/8.1.28/ofi/gnu/10.3
    export LD_LIBRARY_PATH="${MPI_ARCH_PATH}/lib:${LD_LIBRARY_PATH}"
    export PATH="${MPI_ARCH_PATH}/bin:${PATH}"
    export FOAM_MPI=mpich-8.1.28
    export MPI_HOME=/opt/cray/pe/mpich/8.1.28/ofi/gnu/10.3
    #export FOAM_MPI=mpich2-1.1.1p1
    #export MPI_HOME=$WM_THIRD_PARTY_DIR/$FOAM_MPI
    #export MPI_ARCH_PATH=$WM_THIRD_PARTY_DIR/platforms/$WM_ARCH$WM_COMPILER/$FOAM_MPI


    _foamAddPath    $MPI_ARCH_PATH/bin


    # 64-bit on OpenSuSE 12.1 uses lib64 others use lib
    _foamAddLib     $MPI_ARCH_PATH/lib$WM_COMPILER_LIB_ARCH
    _foamAddLib     $MPI_ARCH_PATH/lib


    _foamAddMan     $MPI_ARCH_PATH/share/man
    ;;
    ```

Before you install OpenFOAM, make sure to load `Prgenv-gnu`.
This will load gcc and cray-mpich. 
Make sure the same module is loaded at runtime.

<!-- ## OpenFOAM on Kestrel -->

## Running OpenFOAM cases using Modules

There are several modules for builds of OpenFOAM. After logging in to a CPU node on Kestrel, please use the `module avail` command to view available versions. 

```
CPU $ module avail openfoam
----------------------------- /nopt/nrel/apps/cpu_stack/modules/default/application -----------------------------
   openfoam/v2306-openmpi-gcc      openfoam/9-craympich (D)    openfoam/11-craympich
   openfoam/v2406-craympich-gcc    openfoam/9-ompi             openfoam/12-intelmpi
```


??? example "Sample job script: Kestrel"


    ```
    #!/bin/bash
    #SBATCH --job-name=myOpenFOAMjob
    #SBATCH --account=<your-account-name>
    #SBATCH --output=foamOutputLog.out
    #SBATCH --error=foamErrorLog.out
    #SBATCH --mail-user=<yourEmailAddress>@nlr.gov 
    #SBATCH --nodes=2
    #SBATCH --partition=hbw
    #SBATCH --ntasks-per-node=104 # set number of MPI ranks per node
    #SBATCH --time=04:00:00
    
    
    module load openfoam/<version>

    decomposePar

    srun -n 200 --cpu-bind=v,rank_ldom rhoReactingBuoyantFoam -parallel >> log.h2

    reconstructPar -time 0:5000  -fields '(H2 X_H2)'
    ```

### Installing additional OpenFOAM packages

Additional packages built on top of the OpenFOAM API can be installed after loading a compatible module. As an example, we show the process to install the [OpenFuelCell2](https://github.com/openFuelCell2/openFuelCell2) package.
```
# Download or clone the required package
$ git clone https://github.com/openFuelCell2/openFuelCell2.git

$ cd openFuelCell2

# Request an interactive node for compiling in parallel
$ salloc --account=<your-account-name> --time=00:30:00 --nodes=1 --ntasks-per-core=1 --ntasks-per-node=104 --cpus-per-task=1 --partition=debug

# Load the module compatible with your package
$ module load openfoam/v2306-openmpi-gcc

# Compile the application with the official instructions from the developers, e.g.
$ cd src
$ ./Allwmake  -j -prefix=${PWD}

# Test
$ cd ../run/SOFC/
$ make mesh
$ export NPROCS=4
$ make decompose
$ make parallel
$ make run
```

### Benchmarks

OpenFOAM v2412 compiled with cray-mpich has been used to perform [strong scaling tests](https://develop.openfoam.com/committees/hpc/-/tree/develop/incompressible/simpleFoam/occDrivAerStaticMesh) of the [DrivAer automobile model](https://www.epc.ed.tum.de/aer/forschungsgruppen/automobilaerodynamik/drivaer/) on Kestrel. The results are shown below for three levels of mesh resolution. For this particular setup, the application has shown to scale poorly beyond 2 nodes. However, for jobs requiring more than 1 node, using high bandwith nodes with `#SBATCH --partition=hbw` in your job script might yield better performance. Since the behaviour is consistent with some user reports about their own setups, we encourage users to switch to newer versions and perform strong & weak scaling [tests](https://hpc-wiki.info/hpc/Scaling) on their own before submitting a new large job.

![<strongScaling>](openfoam_metadata/DrivAerScaling.png "strongScaling"){width=1000}
![<strongScaling>](openfoam_metadata/hbwDrivAerScaling.png "strongScaling"){width=1000}
![<model>](openfoam_metadata/DrivAerModel.png "model"){width=1000}

## OpenFOAM on Kestrel (RHEL 9)

On Kestrel's RHEL 9 CPU nodes, `module avail openfoam` shows a different set of
modules built against the RHEL 9 software stack:

```
CPU $ module avail openfoam

-------------------------- [ Research Applications ] --------------------------
   openfoam/v2512-craympich-gcc    openfoam/13-craympich (D)
   openfoam/v2512-openmpi-gcc
```

Three modules are available on RHEL 9. All are built with GCC 14.2.0 and place
the OpenFOAM solvers and utilities (`simpleFoam`, `blockMesh`, `decomposePar`,
`reconstructPar`, ...) on `PATH`, and set `$WM_PROJECT_DIR`,
`$WM_PROJECT_VERSION`, `$FOAM_MPI`, and `$WM_MPLIB`.

| Module | Distribution / version | MPI (`FOAM_MPI` / `WM_MPLIB`) | Parallel launch |
|--------|------------------------|-------------------------------|-----------------|
| `openfoam/13-craympich` (D) | OpenFOAM.org 13 | `mpich-8.1.32` / `MPICH` | `srun` |
| `openfoam/v2512-craympich-gcc` | OpenFOAM.com v2512 | `cray-mpich` / `CRAY-MPICH` | `srun --mpi=cray_shasta` |
| `openfoam/v2512-openmpi-gcc` | OpenFOAM.com v2512 | `sys-openmpi` / `SYSTEMOPENMPI` (OpenMPI 5.0.3) | `mpirun` (not `srun`) |

`openfoam/13-craympich` is the default (`D`). For the OpenFOAM.com `v2512`
release, choose the Cray MPICH build for best interconnect performance, or the
OpenMPI build if your workflow requires OpenMPI. All three modules
`conflict` with one another, so load only one at a time.

```bash
module load openfoam/v2512-craympich-gcc
```

!!! note "Solver names differ between distributions"
    `openfoam/13-craympich` is the OpenFOAM Foundation (`.org`) release and uses
    the modular `foamRun -solver <name>` driver. The `v2512` modules are the
    OpenFOAM.com (ESI) release and use the classic dedicated solver executables
    (`simpleFoam`, `pimpleFoam`, `rhoReactingBuoyantFoam`, ...) — there is **no
    `foamRun`** in the `v2512` builds.

RHEL 9 CPU nodes have 104 logical cores each. **Cray MPICH has no `mpirun`** —
launch Cray MPICH builds with `srun --mpi=cray_shasta`; launch the OpenMPI
build with `mpirun`.

!!! tip "Prefer the Cray MPICH build for multi-node runs"
    In the maintainer's `pitzDaily` smoke test (32 ranks across 4 nodes), the
    Cray MPICH build ran in **~1.8 s** vs **~19.8 s** for the OpenMPI build
    (~11× faster). Spack OpenMPI falls back to TCP transport on Slingshot,
    whereas Cray MPICH uses the OFI/Slingshot fabric natively. Use the OpenMPI
    build only if your workflow requires OpenMPI-specific `mpirun` features.

??? example "Sample job script: Kestrel (RHEL 9) — Cray MPICH"

    ```bash
    #!/bin/bash
    #SBATCH --job-name=myOpenFOAMjob
    #SBATCH --account=<your-account-name>
    #SBATCH --output=foamOutputLog.out
    #SBATCH --error=foamErrorLog.out
    #SBATCH --nodes=4
    #SBATCH --ntasks-per-node=104
    #SBATCH --time=04:00:00
    #SBATCH --mem=220G

    module load openfoam/v2512-craympich-gcc

    cd $SLURM_SUBMIT_DIR

    NRANKS=$SLURM_NTASKS            # 4 x 104 = 416

    blockMesh
    foamDictionary -entry numberOfSubdomains -set $NRANKS system/decomposeParDict
    foamDictionary -entry method             -set scotch  system/decomposeParDict
    decomposePar -force

    srun --mpi=cray_shasta --cpu-bind=cores simpleFoam -parallel

    reconstructPar -latestTime
    ```

    For the default `openfoam/13-craympich` module, load it instead and launch
    with plain `srun` (no `--mpi=cray_shasta` required, though it is supported).
    OpenFOAM 13 uses the modular driver, so replace the solver line with, e.g.:

    ```bash
    module load openfoam/13-craympich
    srun --cpu-bind=cores foamRun -parallel
    ```

??? example "Sample job script: Kestrel (RHEL 9) — OpenMPI"

    The OpenMPI build has no PMIx, so `srun` will **not** launch it correctly
    (each rank reports world size = 1) — use `mpirun`. For multi-node runs the
    OpenFOAM `WM_*`/`FOAM_*` environment must be forwarded to remote ranks with
    `-x`, otherwise the ranks cannot find OpenFOAM's libraries.

    ```bash
    #!/bin/bash
    #SBATCH --job-name=myOpenFOAMjob
    #SBATCH --account=<your-account-name>
    #SBATCH --output=foamOutputLog.out
    #SBATCH --error=foamErrorLog.out
    #SBATCH --nodes=4
    #SBATCH --ntasks-per-node=104
    #SBATCH --time=04:00:00
    #SBATCH --mem=220G

    module load openfoam/v2512-openmpi-gcc

    cd $SLURM_SUBMIT_DIR

    NRANKS=$SLURM_NTASKS            # 4 x 104 = 416

    blockMesh
    foamDictionary -entry numberOfSubdomains -set $NRANKS system/decomposeParDict
    foamDictionary -entry method             -set scotch  system/decomposeParDict
    decomposePar -force

    mpirun -np $NRANKS \
        --map-by ppr:$SLURM_NTASKS_PER_NODE:node \
        -x PATH -x LD_LIBRARY_PATH \
        -x WM_PROJECT_DIR -x WM_OPTIONS \
        -x FOAM_LIBBIN -x FOAM_APPBIN \
        -x FOAM_USER_LIBBIN -x FOAM_USER_APPBIN \
        -x WM_PROJECT_USER_DIR \
        simpleFoam -parallel

    reconstructPar -latestTime
    ```

    On first contact with the Slingshot network you may see a benign
    `Open MPI failed an OFI Libfabric library call (fi_domain)` warning; OpenMPI
    falls back to a working transport and the run proceeds. It can be ignored.

!!! note "Case must be on a shared filesystem"
    For multi-node runs, every rank reads/writes the decomposed `processor*/`
    directories, so the case directory must live on a shared filesystem
    (`/scratch/$USER/...` or `/projects/<project>/...`), **not** `/tmp`.

Make sure the same module is loaded at runtime as was used to prepare the case,
and that the number of MPI ranks matches `numberOfSubdomains` in
`system/decomposeParDict`. Each `v2512` module prints the path to its own
`README.md` on load, which contains the full run instructions, `srun`/`mpirun`
tuning knobs, and the validated benchmark configuration:

- Cray MPICH: `/nopt/nlr/apps/kestrel-cpu/software/openfoam/openfoam_v2512/openfoam_v2512_craympich/README.md`
- OpenMPI: `/nopt/nlr/apps/kestrel-cpu/software/openfoam/openfoam_v2512/openfoam_v2512_openmpi/README.md`

## SPUMA (GPU OpenFOAM) on Kestrel

SPUMA runs OpenFOAM solvers on NVIDIA H100 GPUs (`gpu-h100s` and `gpu-h100`
partitions). It is a separate build from the CPU `openfoam` modules above, so
do not load both at once.

| Module | OpenFOAM base | Toolchain | GPU target |
|--------|---------------|-----------|------------|
| `spuma/2512` | OpenFOAM v2512 (`1ff2d45c00` build) | `nvidia/26.1`, `cudatoolkit/12.9` | H100 (sm_90) |

The module loads its own toolchain (`nvidia/26.1`, `cudatoolkit/12.9`, and the
Cray compiler environment), so nothing needs to be loaded first:

```bash
module load spuma/2512
```

SPUMA needs the Kestrel GPU module stack. That is the default on the GPU login
node (`kl5`) and in jobs submitted from it. From the CPU login node (`kl3`), or
in a job submitted from it, the load stops with an error that says the GPU stack is
not active. Start your session or job script with these lines instead:

```bash
source /nopt/nlr/apps/kestrel-gpu/lmod/lmod/init/bash
module use /nopt/nlr/apps/kestrel-gpu/modules
module load Core/26.05 application/26.05
module load spuma/2512
```

GPU solvers need the memory-pool option on every run:

```bash
simpleFoam -pool fixedSizeMemoryPool -poolSize 10
```

Pre- and post-processing utilities such as `blockMesh`, `decomposePar` and
`mapFields` do not take the pool option and run without it.

!!! note "Use `bash ./Allrun` for tutorial scripts"
    Tutorial `Allrun` scripts start with `#!/bin/bash -l`, which resets the
    environment and causes `WM_PROJECT_DIR: parameter null or not set`. Run them
    as `bash ./Allrun` from a step where the module is loaded.

!!! note "Coded function objects need `nvc++`"
    Coded function objects are compiled at solver startup. Run them from a step
    where the `spuma/2512` module is loaded, or the solver stops with
    `nvc++: No such file or directory`.

??? example "Sample GPU job script: 4 H100 GPUs, multi-GPU case"

    ```bash
    #!/bin/bash
    #SBATCH --job-name=spuma-occ
    #SBATCH --account=<your-account-name>
    #SBATCH --partition=gpu-h100s
    #SBATCH --nodes=1
    #SBATCH --ntasks-per-node=128
    #SBATCH --gres=gpu:4
    #SBATCH --mem=320G
    #SBATCH --time=04:00:00
    #SBATCH --output=spuma-%j.out

    source /nopt/nlr/apps/kestrel-gpu/lmod/lmod/init/bash
    module use /nopt/nlr/apps/kestrel-gpu/modules
    module load Core/26.05 application/26.05
    module load spuma/2512
    export have_cuda=true NVARCH=90
    set +u; source /nopt/nlr/apps/kestrel-gpu/software/spuma/spuma/etc/bashrc; set -u

    cp -r /nopt/nlr/apps/kestrel-gpu/software/spuma/examples/occDrivAerStaticMesh ~/occDrivAer
    cd ~/occDrivAer
    bash ./Allrun > log.allrun 2>&1
    ```

    The `occDrivAerStaticMesh` case needs 4 GPUs (`nCores 4` in
    `system/include/caseDefinition`) and uses `srun -n 4` from its `Allrun`.
    The full case runs `endTime 4000`; set `endTime 20` for a short check.

### Additional solvers

Besides the standard OpenFOAM v2512 GPU solvers, the `spuma/2512` module provides:

- **OpenQBMM** population-balance and moment-method solvers (for example `pbeFoam`,
  `pbeTransportFoam`, `mixingFoam`, `explicitRhoFoam`, `polydisperseBubbleFoam`). They load and
  `pbeFoam` has been run on the GPU build; the others have not been tested yet.
- **Avalanche** finite-area solvers (`faSavageHutterFoam`, `faParkerFukushimaFoam`,
  `faTwoLayerAvalancheFoam`) and utilities (`slopeMesh`, `releaseAreaMapping`, `gridToSTL`). They run, but
  are slow for small finite-area meshes, so request a generous time limit: the `entrainment` tutorial
  takes about 13 minutes and `simpleslope` about 20.

The PETSc coupling (`petsc4Foam`), ADIOS output, ParaView Catalyst and run-time VTK post-processing
are not available in this build.

For installation details, the build procedure, the list of tested tutorials
with their expected results, and troubleshooting, see the SPUMA guides in the
shared software folder:

- Running SPUMA: `/nopt/nlr/apps/kestrel-gpu/software/spuma/SPUMA_running.md`
- Installing SPUMA: `/nopt/nlr/apps/kestrel-gpu/software/spuma/SPUMA_installation.md`

## OpenFOAM on Gila

Two versions are available on Gila. OpenFOAM 11 is the default.

```
$ module load application
$ module avail openfoam

-------- [ Research Applications ] --------
   openfoam/11-gcc (D)    openfoam/13-gcc

  Where:
   D:  Default Module
```

Load the module:

```bash
module load application
module load openfoam/13-gcc
```

### Running on Gila

!!! warning "Use `mpirun`, not `srun`, on Gila"
    There is a PMIx version mismatch between the OpenFOAM OpenMPI build and the
    SLURM version on Gila. Jobs launched with `srun` will hang or fail.
    Use `mpirun` as shown in the example below.

OpenMPI does not forward the shell environment to remote ranks. Without an
explicit `source` step on each rank, remote processes cannot find OpenFOAM's
shared libraries. Wrap every solver call with `bash -c "source ..."`:

```bash
OF_BASHRC=/nopt/nrel/apps/software/openfoam/13/OpenFOAM-13/etc/bashrc

mpirun -np $SLURM_NTASKS \
  bash -c "source $OF_BASHRC && foamRun -parallel"
```

### Sample batch script

??? example "OpenFOAM 13 — `sbatch` script (Gila)"

    ```bash
    #!/bin/bash
    #SBATCH --job-name=of13_run
    #SBATCH --nodes=2
    #SBATCH --ntasks-per-node=60
    #SBATCH --mem=200G
    #SBATCH --partition=amd
    #SBATCH --account=<your_account>
    #SBATCH --time=4:00:00

    module load application
    module load openfoam/13-gcc

    OF_BASHRC=/nopt/nrel/apps/software/openfoam/13/OpenFOAM-13/etc/bashrc

    decomposePar
    mpirun -np $SLURM_NTASKS \
      bash -c "source $OF_BASHRC && foamRun -parallel"
    reconstructPar
    ```

### Scaling test

A ready-to-run benchmark (1.62M-cell LES channel flow, 50 steps) is placed at
`/nopt/nrel/apps/software/openfoam/13/scaling_test/`.

```bash
# 1. Copy to your work area
cp -r /nopt/nrel/apps/software/openfoam/13/scaling_test ~/my_scaling_test
cd ~/my_scaling_test

# 2. Request an interactive allocation (adjust account and NP as needed)
salloc -A <your_account> -t 01:00:00 --nodes=2 --ntasks-per-node=60 \
       --mem=200G --partition=amd

# 3. SSH into a compute node to get the full SLURM environment
srun --pty bash

# 4. Load modules and run
module load application && module load openfoam/13-gcc
./run_scaling_test.sh 32          # pass NP; defaults to $SLURM_NTASKS
```

The script runs `blockMesh`, `decomposePar`, and `foamRun` automatically and
prints an execution-time summary. A `sbatch_scaling_sweep.sh` template is
included for sweeping across multiple rank counts.

Scaling results measured on 2 × AMD EPYC nodes (`amd` partition):

| NP | ExecutionTime (s) | Speedup | Cells/rank |
|----|------------------|---------|------------|
|  4 |            137.3 |   1.00× |    405,000 |
|  8 |             84.2 |   1.63× |    202,500 |
| 16 |             69.0 |   2.00× |    101,250 |
| 32 (2 nodes) |   80.9 |   1.65× |     50,625 |
| 32 (1 node)  |   20.5 |   6.69× |     50,625 |

NP=16 is the sweet spot for this 1.62M-cell mesh. The cross-node NP=32 case
regresses because 50k cells/rank is too small for inter-node MPI overhead to
pay off. Single-node NP=32 is ~4× faster than cross-node NP=32, confirming the
cell-count-per-rank guidance below.

| Cells/rank      | Expected behaviour                 |
|-----------------|------------------------------------|
| > 500,000       | Under-utilised — use more ranks    |
| 100,000–500,000 | Good (70–90% efficiency)           |
| 50,000–100,000  | Moderate (40–70%)                  |
| < 50,000        | MPI overhead dominates             |
