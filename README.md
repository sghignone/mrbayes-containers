# MrBayes

Apptainer/Singularity recipes for [MrBayes](https://github.com/NBISweden/MrBayes), a program for Bayesian inference and model choice across a wide range of phylogenetic and evolutionary models, built with MPI support for multi-core servers.

## Why a container instead of a bare installation

- **Nothing to compile on the server.** MPICH and MrBayes (and BEAGLE) are built once, in the recipe. On the server you need only Apptainer: no compilers, no root, no environment modules. The image runs as your normal user.
- **The same software everywhere.** One `.sif` file runs the same way on a laptop, a workstation or a large multi-core server. With the same seed, the same input gives the same output: in our tests the Alpine and Ubuntu images gave identical results.
- **Exact versions, on record.** The MrBayes tag, MPICH version and base OS are fixed in the recipe and stored in the image labels (`apptainer inspect`), ready for the methods section of a paper. Several versions can sit side by side, e.g. 3.2.7a to rerun an old analysis and 3.2.10 for new ones.
- **MPI built for large servers.** Bare installs often link MrBayes to whatever MPI the system offers. Old MPICH builds (ch3 device) fall back to TCP between local ranks and crash on large servers. These images use MPICH 4 with the ch4 device and shared memory (see "Why these recipes" for what has been tested so far).
- **Isolated from the host.** Operating-system upgrades or other software on the server cannot break MrBayes, and MrBayes cannot break them.
- **Small and easy to archive.** The Alpine image is about 43 MB. It can be copied as a single file, kept with the data and deposited (e.g. on Zenodo) together with the results.
- **No speed penalty.** Apptainer runs MrBayes as an ordinary process with direct access to CPU, memory and `/dev/shm`. SSE, AVX and FMA are enabled.

**Limits:** these images target one server, with any number of cores. Runs across several nodes need the host MPI (Apptainer hybrid mode) and have not been tested.

## Variants

| Recipe | Docker Hub tag | Base | BEAGLE | Image size* |
|--------|----------------|------|--------|-------------|
| `mrbayes_3.2.10-alpine.def` | `3.2.10-alpine` | alpine:3.25 (musl) | no | ~43 MB |
| `mrbayes_3.2.10-ubuntu.def` | `3.2.10-ubuntu` | ubuntu:24.04 (glibc) | no | ~146 MB |
| `mrbayes_3.2.10-alpine-beagle.def` | `3.2.10-alpine-beagle` | alpine:3.25 (musl) | 4.2.0, CPU | ~54 MB |
| `mrbayes_3.2.10-ubuntu-beagle.def` | `3.2.10-ubuntu-beagle` | ubuntu:24.04 (glibc) | 4.2.0, CPU | ~158 MB |

\* Uncompressed size of the equivalent Docker image used for testing.

All variants run MrBayes 3.2.10 with MPI (MPICH 4.3.2, ch4 device). The recipes are multi-stage: compilers, headers and sources stay in the build stage, and the final image holds only MPICH, MrBayes (and BEAGLE) with their run-time libraries. MrBayes is built from its release tag with SSE, AVX and FMA enabled.

**Which one to pull**

- **Alpine or Ubuntu**: Alpine is the smallest. Ubuntu (glibc) is the conservative choice if a site policy or a host library requires glibc. Both give the same results with the same seed.
- **With or without BEAGLE**: the BEAGLE variants use the CPU only (SSE kernels, OpenMP threads; no GPU is needed or used). In the BEAGLE images `usebeagle=yes` is the default; add `set usebeagle=no;` to use MrBayes' own likelihood code. Whether BEAGLE is faster depends on the data (number of site patterns, protein vs. nucleotide models) and the CPU, so time a short run of your own data with both before a long analysis.

Compared with 3.2.7a, MrBayes 3.2.8–3.2.10 fix, among others, the proposal ratio of the NodeSlider move for non-clock trees (wrong since 3.2.4) and the synchronisation of amino-acid frequencies with mixed models (`aamodelpr=mixed`). See the MrBayes [NEWS](https://github.com/NBISweden/MrBayes/blob/develop/NEWS).

## Pull

Once published on Docker Hub, pull the variant you need with Apptainer:

```bash
apptainer pull mrbayes_3.2.10-alpine.sif docker://sghignone/docker.mrbayes:3.2.10-alpine
apptainer pull mrbayes_3.2.10-alpine-beagle.sif docker://sghignone/docker.mrbayes:3.2.10-alpine-beagle
```

## Build from the recipes

```bash
apptainer build mrbayes_3.2.10-alpine.sif mrbayes_3.2.10-alpine.def
apptainer build mrbayes_3.2.10-ubuntu.sif mrbayes_3.2.10-ubuntu.def
apptainer build mrbayes_3.2.10-alpine-beagle.sif mrbayes_3.2.10-alpine-beagle.def
```

## Run

```bash
# serial
apptainer run mrbayes_3.2.10-alpine.sif analysis.nex

# MPI on one large server: one rank per chain
apptainer exec mrbayes_3.2.10-alpine.sif mpirun -np 192 mb analysis.nex
```

Notes for large servers:

- MrBayes parallelises over chains, so the number of MPI ranks must not exceed `nruns × nchains` (e.g. `nruns=4 nchains=48` for 192 ranks).
- MPICH uses shared memory (`/dev/shm`) between local ranks. Apptainer shares the host `/dev/shm` by default; if you run with `--containall`, add `--ipc`.
- With `append=yes` in the `mcmc` command an interrupted run restarts from its last checkpoint.

## Why these recipes

The previous recipe (alpine:3.11, MPICH 3.2, ch3 device; still available at the git tag [`mrbayes_3.2.7a-alpine-mpi-legacy`](https://github.com/sghignone/MrBayes/blob/mrbayes_3.2.7a-alpine-mpi-legacy/Singularity.3.2.7a-mpi)) worked on small machines but failed on a 192-core, 1 TB server: MPICH fell back to TCP between local ranks and aborted (`socksm.c` assertion) during long runs, and the ch3:nemesis device crashes above 176 ranks. All new variants use the MPICH ch4 device. Testing so far, in a 4-core cloud container with Docker images built from the same steps: with 192 ranks only start-up was checked (all ranks start and exchange chains); complete runs, including `sump`/`sumt`, were done with 16 ranks, with and without BEAGLE. The recipes have not yet been tested with Apptainer on a real 192-core server.
