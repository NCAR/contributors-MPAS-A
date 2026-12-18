# Development Workflows

## Branches

Work happens on a topic branch off `develop`:

```bash
git checkout develop
git pull upstream develop
git checkout -b feature/short-descriptive-name
```

Use prefixes (`feature/`, `bugfix/`, `optimize/`, `gpu/`) so the purpose is
obvious from `git branch -a`.

## New features

Identify which cores, modules, and Registry entries you'll touch before
writing code. Mirror existing patterns: new physics schemes follow the
existing ones in `core_atmosphere/physics/`; new diagnostics live under
`diagnostics/`.

Default namelist values should preserve current behavior. If you add a
field to the default `output` stream, explain in the PR why it belongs
there, since it makes every user's history files larger.

User-facing changes need an update to the
[User's Guide](https://www2.mmm.ucar.edu/projects/mpas/site/documentation/users_guide.html);
internal interfaces use [FORD](standards.md#ford-documentation). Tests are
covered in [Testing](testing.md).

## Bug fixes

If the bug is compiler-specific, note the compiler and version in the
commit message, along with how you found it. The smallest change that
fixes the bug, in a stand-alone PR, is the easiest to review and to
backport.

## Optimization

Profile first. Establish a baseline (runtime, memory, scaling on a
representative case), optimize one axis at a time, and measure after each
change. Check correctness with a bit-for-bit comparison or ECT; see
[Testing](testing.md).

## GPU acceleration (OpenACC)

The dycore is fully ported to OpenACC. v8.4.0 added two patterns worth
following in new GPU code:

- **Batched data movement.** Most fields transfer once at the start and end
  of a dynamics step rather than per routine.
- **GPU-aware MPI halo exchanges.** Set `config_gpu_aware_mpi = .true.` in
  `&development` when linked against a GPU-aware MPI to skip host staging.

Use explicit `enter data`/`exit data` regions at routine boundaries with
`present(...)` clauses on parallel loops:

```fortran
!$acc parallel loop collapse(2) present(field, mesh)
do iCell = 1, nCells
    do k = 1, nVertLevels
        ! computation
    end do
end do
!$acc end parallel loop
```

Build with `OPENACC=true`. Validate against the CPU output.
