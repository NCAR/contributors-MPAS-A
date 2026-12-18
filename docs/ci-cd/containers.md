# Containers & Configuration

## Containers

Builds run inside the NCAR CISL `hpcdev` images
([ncarcisl/hpcdev-x86_64](https://hub.docker.com/r/ncarcisl/hpcdev-x86_64/tags)),
which include the compiler, MPI, NetCDF, PnetCDF and PIO. The image name is
a template in `ci-config.env`:

```bash
CONTAINER_IMAGE="docker.io/ncarcisl/hpcdev-x86_64:almalinux9-{compiler}-{mpi}-26.02"
```

The `resolve-container` action fills in `{compiler}` and `{mpi}`.

## `ci-config.env`

[`.github/ci-config.env`](https://github.com/MPAS-Dev/MPAS-Model/blob/develop/.github/ci-config.env)
holds the settings that the workflows and actions share, so most changes
need only this one file:

| Setting | Purpose |
|---------|---------|
| `CONTAINER_IMAGE` | Image template; `CONTAINER_IMAGE_<compiler>` overrides it for one compiler |
| `CONTAINER_COMPILER_<name>`, `CONTAINER_MPI_<name>` | Map CI names to Docker Hub tag names (e.g. `gcc` → `gcc14`) |
| `MAKE_TARGET_<compiler>` | MPAS Makefile target (`gcc` → `gnu`, `oneapi` → `intel`, `nvhpc` → `nvhpc`) |
| `NVHPC_TARGET_ARCH` | Target flag for NVHPC builds (default `-tp=px`, portable across CI hosts) |
| `<FAMILY>_EXTRA_MAKE_FLAGS` | Extra `make` arguments for one compiler family (`GCC`, `NVHPC`, `ONEAPI`, `CLANG`) |
