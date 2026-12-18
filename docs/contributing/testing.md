# Testing

Please test your changes and describe the tests in your commit messages
and PR, so reviewers can see how you know the change is correct. If the
test could be useful to others, consider contributing it too.

## Test types

| Type | What it does | Use for |
|------|--------------|---------|
| **Unit** | Tests one subroutine or module | Operators, kernels, utilities |
| **Integration** | Runs a small case end-to-end | Anything touching the time loop or namelist |
| **BFB** | Bit-for-bit comparison between two runs | I/O paths, MPI decomposition, refactors that must be exactly equivalent |
| **ECT** | Statistical consistency across a perturbed ensemble | Science-neutral changes that are not bit-for-bit |
| **Performance** | Wall-clock and scaling | Optimization PRs |

## Bit-for-bit (BFB) comparison

Run the same case with and without your change (same mesh, namelist, MPI
ranks and compiler flags) and compare the output. Identical files pass
with `cmp`; if they differ only in metadata such as timestamps, compare
the variable data instead (for example with `ncdump` or a short Python
script). If the results are not bit-for-bit, say so in the PR and
explain why.

## Ensemble Consistency Test (ECT)

Some changes, such as compiler optimizations or GPU ports, change results
at round-off level and can't be bit-for-bit. ECT checks whether such a
change stays within the spread of an ensemble of runs with tiny initial
perturbations. See [PyCECT](https://github.com/NCAR/PyCECT) and
Price-Broncucia et al. (2025),
[doi:10.5194/gmd-18-2349-2025](https://doi.org/10.5194/gmd-18-2349-2025).

## Automated testing

Every PR to `develop` is built with several compilers; see
[CI/CD](../ci-cd/index.md). The CI builds the code but does not run the
model, so the tests above are still up to you.
