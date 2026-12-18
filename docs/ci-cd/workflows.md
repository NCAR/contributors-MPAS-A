# Workflows & Triggers

## Files

```
.github/
├── ci-config.env                 # containers, make targets, compiler flags
├── actions/
│   ├── build-mpas/               # builds one core with one compiler
│   └── resolve-container/        # picks the container image
└── workflows/
    ├── _build-compiler.yml       # reusable: build both cores for one compiler + MPI
    ├── build-gcc-mpich.yml
    ├── build-intel-mpich.yml
    └── build-nvhpc-mpich.yml
```

Each `build-*.yml` file is a short caller that passes a compiler and MPI to
`_build-compiler.yml`. The reusable workflow builds `atmosphere` first and
then `init_atmosphere` in the same source tree; if the atmosphere build
fails, the second build is skipped.

`_build-compiler.yml` also accepts `io` (`smiol` or `pio`, default
`smiol`) and `precision` (`single` or `double`, default `single`).

## Triggers

The build workflows run on:

- a pull request to `develop`,
- a push to `master` (for example a release),
- manual dispatch from the Actions tab (`workflow_dispatch`). GitHub only
  offers this for workflows on the default branch, `master`, so it becomes
  available once the workflows are part of a release.

To rerun the checks on an existing PR, push a new commit, or close and
reopen the PR.
