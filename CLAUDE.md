# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

AutoDMP is a GPU-accelerated VLSI macro placement tool built on [DREAMPlace](https://github.com/limbo018/DREAMPlace). It combines:
- **DREAMPlace**: GPU-accelerated global placement (30x speedup over CPU)
- **ABCDPlace**: GPU-accelerated detailed placement (16x speedup)
- **AutoDMP enhancements**: Simultaneous macro and standard cell placement
- **MOBO tuner**: Multi-objective Bayesian hyperparameter optimization (BOHB/MOBOHB via HPBandster)

Input formats: Bookshelf (`.aux`/`.nodes`/`.nets`/`.pl`/`.scl`) or LEF/DEF. Configuration per run is a JSON file (see `test/ispd2005/adaptec1.json` as example).

## Build

Requires: Python 3.5+, GCC 5.1+, CMake 3.14+, Boost 1.55+, Bison 3.3+, OpenMP, ZLIB, PyTorch 1.6+. CUDA 9.1+ is optional (enables GPU acceleration).

```bash
# Pull submodules first
git submodule init && git submodule update

# Install Python dependencies
pip install -r requirements.txt

# Build
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=../install -DPYTHON_EXECUTABLE=$(which python)
make
make install

# Clean
rm -r build
```

Key CMake flags:
- `-DCMAKE_CUDA_FLAGS=-gencode=arch=compute_80,code=sm_80` — override GPU compute capability (default 6.0)
- `-DCMAKE_CXX_ABI=0|1` — must match ABI used to compile PyTorch (default 0)

Docker alternative: `docker build . --file Dockerfile --tag dreamplace:cuda`

## Running

**Important**: Run placement from the **install directory** (after `make install`), not the source root.

```bash
# Full placement with JSON config
python dreamplace/Placer.py test/ispd2005/adaptec1.json

# NVDLA test: Multi-objective Bayesian optimization (20 iterations, 2 workers, GPU 1)
./tuner/run_tuner.sh 1 1 \
  test/nvdla_nangate45_51/configspace.json \
  test/nvdla_nangate45_51/NV_NVDLA_partition_c.aux \
  test/nvdla_nangate45_51/nvdla_ppa.json \
  "" 20 2 0 0 10 ./tuner test/nvdla_nangate45_51/mobohb_log
```

## Tests

```bash
# Run all operator unit tests
python unittest/unittests.py

# Run a single operator unit test
python unittest/ops/hpwl_unittest.py

# Download ISPD 2005/2015 benchmarks
python benchmarks/ispd2005_2015.py
```

Unit tests live in `unittest/ops/` and follow the naming pattern `*_unittest.py`.

## Architecture

### Core Placement Engine (`dreamplace/`)

The placement flow is:

```
Placer.py           → top-level entry; orchestrates the full flow
  Params.py         → loads JSON config into a params object
  PlaceDB.py        → parses input (Bookshelf/LEF/DEF) into placement database
  NonLinearPlace.py → runs multi-stage global placement using Nesterov's method
    BasicPlace.py   → base class; constructs op graph from PlaceDB
    PlaceObj.py     → builds the differentiable objective (wirelength + density)
    EvalMetrics.py  → computes HPWL and overflow metrics per iteration
    NesterovAcceleratedGradientOptimizer.py → custom optimizer
```

`PlaceObj` assembles the objective from ops in `dreamplace/ops/`. Each op is a PyTorch-compatible module wrapping compiled C++/CUDA kernels.

### Operators (`dreamplace/ops/`)

30+ specialized operators, each structured as: Python wrapper + C++/CUDA source + `CMakeLists.txt`. Key groups:
- **Wirelength**: `weighted_average_wirelength`, `hpwl`
- **Density/electrostatics**: `density_map`, `electric_potential`, `dct` (for FFT-based density)
- **Legalization**: `macro_legalize`, `greedy_legalize`, `abacus_legalize`
- **Detailed placement**: `global_swap`, `k_reorder`, `legality_check`
- **Routability**: `rudy`, `pin_utilization`
- **Constraints**: `fence_region`, `move_boundary`
- **I/O**: `place_io` (C++ parser via Limbo/pybind11)

### Bayesian Optimization Tuner (`tuner/`)

`run_tuner.sh` launches a master process and N worker processes:
- **`tuner_train.py` (master mode)**: Runs BOHB or MOBOHB optimizer; samples hyperparameter configs from `configspace.json`
- **`tuner_train.py` (worker mode)**: Each worker receives a config, calls `PlacementEngine`, and returns PPA (Power/Performance/Area) metrics
- **`tuner_worker.py`**: Defines `AutoDMPWorker` extending HPBandster's `Worker`
- **`tuner_analyze.py`**: Post-run analysis and Pareto frontier visualization

The hyperparameter search space is defined in `configspace.json` (ConfigSpace format). Reference PPA targets for normalization are in `*_ppa.json`.

### Physical Design Flow (`scripts/`)

Integration with Cadence Innovus for full RTL-to-GDS. Requires files from [TILOS-MacroPlacement](https://github.com/TILOS-AI-Institute/MacroPlacement). `run_invs_AutoDMP.tcl` is the main entry; `generate_bookshelf.tcl` converts DEF to Bookshelf format for AutoDMP.

### Third-party Dependencies (`thirdparty/`)

Git submodules: **Limbo** (LEF/DEF/Bookshelf parsers), **pybind11** (Python/C++ bindings), **CUB** (CUDA primitives), **munkres-cpp** (Hungarian algorithm), **flute-3.1** (Steiner tree), **NCTUgr** (global router).

## Key Configuration

`dreamplace/params.json` documents every tunable parameter with defaults and descriptions — consult it before modifying placement behavior. Per-run JSON configs (e.g., `test/ispd2005/adaptec1.json`) override these defaults.

`tuner/configspace.json` defines the hyperparameter search space for MOBO; modify this to explore different parameter ranges without changing Python code.
