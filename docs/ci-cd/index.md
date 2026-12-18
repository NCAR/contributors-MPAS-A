# CI/CD Overview

MPAS-Model uses GitHub Actions to check that the code builds. The workflows
live in [`.github/`](https://github.com/MPAS-Dev/MPAS-Model/tree/develop/.github)
on the `develop` branch of
[MPAS-Dev/MPAS-Model](https://github.com/MPAS-Dev/MPAS-Model).

## What runs

Each PR to `develop` builds both executables, `atmosphere_model` and
`init_atmosphere_model`, with three compilers:

| Workflow | Compiler | MPI |
|----------|----------|-----|
| BUILD: GNU + MPICH (CPU) | GCC 14 | MPICH |
| BUILD: Intel OneAPI + MPICH (CPU) | Intel oneAPI | MPICH |
| BUILD: NVHPC + MPICH (CPU) | NVHPC | MPICH |

Builds use single precision and SMIOL by default, and run in
[containers](containers.md) with the libraries already installed.

These are build tests only: CI does not run the model or compare results.
Please still test your change as described in
[Testing](../contributing/testing.md).

## Reading the results

The checks appear at the bottom of the PR. Each build job writes a short
summary (built, skipped or failed, with the build environment and
command) on the run's summary page, and uploads the build logs as an
artifact for 7 days. If a build fails, the log usually shows the first
compiler error near the end.

More CI, such as model runs and result validation, is being developed in
[NCAR/MPAS-Model-CI](https://github.com/NCAR/MPAS-Model-CI).
