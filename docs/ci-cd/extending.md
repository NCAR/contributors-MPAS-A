# Extending CI

## Adding a compiler or MPI

1. Check that an `hpcdev` image exists for the combination (see
   [Containers](containers.md)), and add any name mapping or
   `MAKE_TARGET_<compiler>` entry it needs to `ci-config.env`.
2. Copy one of the `build-*.yml` callers, rename it, and set `compiler`
   and `mpi`:

    ```yaml
    name: "BUILD: GNU + OpenMPI (CPU)"

    on:
      workflow_dispatch:
      push:
        branches: [master]
      pull_request:
        branches: [develop]

    jobs:
      build:
        uses: ./.github/workflows/_build-compiler.yml
        with:
          compiler: gcc
          mpi: openmpi
    ```

3. To build with PIO or in double precision, add `io: pio` or
   `precision: double` under `with:`.

## Changing a container or flag

Edit `ci-config.env`; the workflows read it at run time. Upgrading the
container tag there updates all compilers at once.

## Proposing changes

CI changes go through the usual PR process against `develop`. Since
`workflow_dispatch` only works for workflows already on the default
branch (`master`), a new workflow is tested through its PR: the
`pull_request` trigger runs it from your branch.
