# mrbayes-containers

[![MrBayes 3.2.10](https://img.shields.io/badge/MrBayes-3.2.10-2E7D32)](https://github.com/NBISweden/MrBayes)
[![MPICH 4.3.2](https://img.shields.io/badge/MPI-MPICH%204.3.2%20ch4-5C6BC0)](https://www.mpich.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](#docker)
[![Apptainer / Singularity](https://img.shields.io/badge/Apptainer%20%2F%20Singularity-ready-1D2D44)](#apptainer--singularity)
[![Apptainer SIF on GHCR](https://img.shields.io/badge/SIF-ghcr.io-1D2D44?logo=github)](https://github.com/users/sghignone/packages/container/package/mrbayes-containers)
[![Docker pulls](https://img.shields.io/docker/pulls/sghignone/docker.mrbayes?logo=docker&logoColor=white)](https://hub.docker.com/r/sghignone/docker.mrbayes)
[![Image size (alpine)](https://img.shields.io/docker/image-size/sghignone/docker.mrbayes/3.2.10-alpine?label=size%20alpine)](https://hub.docker.com/r/sghignone/docker.mrbayes/tags)
[![License: MIT](https://img.shields.io/github/license/sghignone/mrbayes-containers)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/sghignone/mrbayes-containers)](https://github.com/sghignone/mrbayes-containers/commits/master)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25169375.svg)](https://doi.org/10.5281/zenodo.25169375)

Docker and Apptainer/Singularity containers for [MrBayes](https://github.com/NBISweden/MrBayes), a program for Bayesian inference and model choice across a wide range of phylogenetic and evolutionary models, built with MPI support for multi-core servers and optional BEAGLE.

![mrbayes-containers at a glance: layer stack of Alpine 3.25 or Ubuntu 24.04, MPICH 4.3.2 (ch4), optional CPU-only BEAGLE 4.2.0 and MrBayes 3.2.10; pull the image with Docker or Apptainer and run it with MPI on one multi-core server; compressed download size 12 MB (alpine), 15 MB (alpine-beagle), 38 MB (ubuntu) and 41 MB (ubuntu-beagle) versus 178 MB (previous image), 222 MB (pegi3s 3.2.7), 243 MB (BioContainers 3.2.10) and 321 MB (evolbioinfo 3.2.9)](docs/mrbayes-containers_infographic.jpg)

## Why a container instead of a bare installation

- **Nothing to compile on the server.** MPICH and MrBayes (and BEAGLE) are built once, in the recipe. On the server you need only Apptainer (or Docker): no compilers, no root, no environment modules. The image runs as your normal user.
- **The same software everywhere.** One `.sif` file runs the same way on a laptop, a workstation or a large multi-core server. With the same seed, the same input gives the same output: in our tests the Alpine and Ubuntu images gave identical results.
- **Exact versions, on record.** The MrBayes tag, MPICH version and base OS are fixed in the recipe and stored in the image labels (`apptainer inspect`), ready for the methods section of a paper. Several versions can sit side by side, e.g. 3.2.7a to rerun an old analysis and 3.2.10 for new ones.
- **MPI built for large servers.** Bare installs often link MrBayes to whatever MPI the system offers. Old MPICH builds (ch3 device) fall back to TCP between local ranks and crash on large servers. These images use MPICH 4 with the ch4 device and shared memory (see "Why these recipes" for what has been tested so far).
- **Isolated from the host.** Operating-system upgrades or other software on the server cannot break MrBayes, and MrBayes cannot break them.
- **Small and easy to archive.** The Alpine image is about 43 MB. It can be copied as a single file, kept with the data and deposited (e.g. on Zenodo) together with the results.
- **No speed penalty.** Apptainer runs MrBayes as an ordinary process with direct access to CPU, memory and `/dev/shm`. SSE, AVX and FMA are enabled.

**Limits:** these images target one server, with any number of cores. Runs across several nodes need the host MPI (Apptainer hybrid mode) and have not been tested.

## Variants

| Moving tag | Fixed tag (release 3.2.10-1) | Base | BEAGLE | Image size* | Recipes |
|----------------|------------------------------|------|--------|-------------|---------|
| `3.2.10-alpine` (= `latest`) | `3.2.10-1-alpine` | alpine:3.25 (musl) | no | ~43 MB | `Dockerfile.alpine`, `mrbayes_3.2.10-alpine.def` |
| `3.2.10-ubuntu` | `3.2.10-1-ubuntu` | ubuntu:24.04 (glibc) | no | ~146 MB | `Dockerfile.ubuntu`, `mrbayes_3.2.10-ubuntu.def` |
| `3.2.10-alpine-beagle` | `3.2.10-1-alpine-beagle` | alpine:3.25 (musl) | 4.2.0, CPU | ~54 MB | `Dockerfile.alpine --build-arg BEAGLE=yes`, `mrbayes_3.2.10-alpine-beagle.def` |
| `3.2.10-ubuntu-beagle` | `3.2.10-1-ubuntu-beagle` | ubuntu:24.04 (glibc) | 4.2.0, CPU | ~158 MB | `Dockerfile.ubuntu --build-arg BEAGLE=yes`, `mrbayes_3.2.10-ubuntu-beagle.def` |
| `3.2.7a-legacy` | `3.2.7a-legacy` | ubuntu:18.04 | no | 178 MB compressed | the 2020 image, kept unchanged |

\* Uncompressed size of the test builds.

All 3.2.10 variants run MrBayes with MPI (MPICH 4.3.2, ch4 device). The builds are multi-stage: compilers, headers and sources stay in the build stage, and the final image holds only MPICH, MrBayes (and BEAGLE) with their run-time libraries. MrBayes is built from its release tag with SSE, AVX and FMA enabled.

**Which one to pull**

- **Alpine or Ubuntu**: Alpine is the smallest. Ubuntu (glibc) is the conservative choice if a site policy or a host library requires glibc. Both give the same results with the same seed.
- **With or without BEAGLE**: the BEAGLE variants use the CPU only (SSE kernels, OpenMP threads; no GPU is needed or used). In the BEAGLE images `usebeagle=yes` is the default; add `set usebeagle=no;` to use MrBayes' own likelihood code. Whether BEAGLE is faster depends on the data (number of site patterns, protein vs. nucleotide models) and the CPU, so time a short run of your own data with both before a long analysis.

> **If you used `latest` before December 2026:** `latest` now points to `3.2.10-alpine`. The previous image (MrBayes 3.2.7a, Ubuntu 18.04) is kept as `3.2.7a-legacy`. MrBayes 3.2.8–3.2.10 fix, among others, the proposal ratio of the NodeSlider move for non-clock trees (wrong since 3.2.4) and the synchronisation of amino-acid frequencies with mixed models (`aamodelpr=mixed`); see the MrBayes [NEWS](https://github.com/NBISweden/MrBayes/blob/develop/NEWS). To rerun an old analysis exactly, pin `3.2.7a-legacy`.

## Versions and tags

Releases of this repository are numbered `<MrBayes version>-<revision>`, e.g. `3.2.10-1`. The revision counts changes to the recipes for the same MrBayes version (`3.2.10-2`, `3.2.10-3`, …) and restarts at 1 when MrBayes changes. Each release is a git tag (`v3.2.10-1`) and publishes the same two kinds of tags on Docker Hub (Docker images) and on the GitHub Container Registry (Apptainer `.sif` images):

- **moving tags**, e.g. `3.2.10-alpine` and `latest`: always the newest revision of that variant;
- **fixed tags**, e.g. `3.2.10-1-alpine`: one build, never overwritten.

For a paper, cite the fixed tag (or the image digest) in the methods, e.g. *MrBayes 3.2.10 (container sghignone/docker.mrbayes:3.2.10-1-alpine)* or, with Apptainer, *ghcr.io/sghignone/mrbayes-containers:3.2.10-1-alpine*.

Docker and Apptainer use **different registries**. Pick the section for the tool installed on your machine: you do not need both.

| You use | Images are on | Command |
|---|---|---|
| Docker (laptop, workstation) | Docker Hub, `sghignone/docker.mrbayes` | `docker pull` |
| Apptainer / Singularity (servers, HPC) | GitHub Container Registry, `ghcr.io/sghignone/mrbayes-containers` | `apptainer pull oras://` |

## Docker

1. Download the image (once):

   ```bash
   docker pull sghignone/docker.mrbayes:3.2.10-alpine
   ```

2. Run MrBayes from the folder that holds your `.nex` file:

   ```bash
   docker run --rm -v "$PWD":/data -w /data sghignone/docker.mrbayes:3.2.10-alpine mb analysis.nex
   docker run --rm --shm-size=4g -v "$PWD":/data -w /data sghignone/docker.mrbayes:3.2.10-alpine \
       mpirun -np 8 mb analysis.nex
   ```

Docker limits `/dev/shm` to 64 MB by default; with many MPI ranks give it more (`--shm-size`).

## Apptainer / Singularity

1. Download the ready-made `.sif` file (once). Copy the line for the variant you want:

   ```bash
   apptainer pull mrbayes_3.2.10-alpine.sif        oras://ghcr.io/sghignone/mrbayes-containers:3.2.10-alpine
   apptainer pull mrbayes_3.2.10-ubuntu.sif        oras://ghcr.io/sghignone/mrbayes-containers:3.2.10-ubuntu
   apptainer pull mrbayes_3.2.10-alpine-beagle.sif oras://ghcr.io/sghignone/mrbayes-containers:3.2.10-alpine-beagle
   apptainer pull mrbayes_3.2.10-ubuntu-beagle.sif oras://ghcr.io/sghignone/mrbayes-containers:3.2.10-ubuntu-beagle
   ```

   This downloads the `.sif` built in GitHub Actions from the `.def` recipe of this repository: nothing to convert, no root access, no account needed. With SingularityCE, write `singularity` in place of `apptainer`.

2. Run it (see "Run" below).

**Alternatives**, if `oras://` does not work on your system (very old Apptainer/Singularity, or a firewall that blocks ghcr.io):

- convert the Docker Hub image to a `.sif` while pulling:

  ```bash
  apptainer pull mrbayes_3.2.10-alpine.sif docker://sghignone/docker.mrbayes:3.2.10-alpine
  ```

- build it yourself from the recipe (needs root or `--fakeroot`):

  ```bash
  apptainer build mrbayes_3.2.10-alpine.sif mrbayes_3.2.10-alpine.def
  ```

Run:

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

The previous recipe (alpine:3.11, MPICH 3.2, ch3 device; still available at the git tag [`mrbayes_3.2.7a-alpine-mpi-legacy`](https://github.com/sghignone/mrbayes-containers/blob/mrbayes_3.2.7a-alpine-mpi-legacy/Singularity.3.2.7a-mpi)) worked on small machines but failed on a 192-core, 1 TB server: MPICH fell back to TCP between local ranks and aborted (`socksm.c` assertion) during long runs, and the ch3:nemesis device crashes above 176 ranks. All new variants use the MPICH ch4 device. Testing so far, in a 4-core cloud container with Docker images built from the same steps: with 192 ranks only start-up was checked (all ranks start and exchange chains); complete runs, including `sump`/`sumt`, were done with 16 ranks, with and without BEAGLE. The recipes have not yet been tested with Apptainer on a real 192-core server.

## Citation

If you use these containers, please cite MrBayes (Ronquist et al. 2012, *Systematic Biology* 61:539–542) and this repository: Ghignone S., *mrbayes-containers*, Zenodo, [doi:10.5281/zenodo.25169375](https://doi.org/10.5281/zenodo.25169375) (all versions; see [CITATION.cff](CITATION.cff)).

## License

The recipes in this repository are released under the [MIT License](LICENSE). The images contain MrBayes (GPL-3.0-or-later), MPICH (MPICH license) and, in the BEAGLE variants, beagle-lib (MIT).
