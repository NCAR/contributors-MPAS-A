# Commit Messages

The diff shows what changed; the commit message is where you record why.
It stays with the code long after the PR discussion is forgotten.

The first ~80 characters show up in `git log --oneline`, so make them
searchable: module or routine names, the compiler and version when
relevant, and the kind of change.

Start the subject line with a prefix that says what kind of change it is:
`debug:` for a bug fix, `optimize:` for a performance or memory improvement,
`feature:` for new functionality, or another label that fits. Readers can
then tell what a commit does at a glance, and `git log --oneline` is easy
to scan.

The body should answer:

- What was the original problem or requirement?
- What did you do? Is this an optimization, a new feature or a bug fix?
- What testing did you do to be confident it's correct?
- What's the measurable impact, based on your testing? (memory saved, speedup, test that now passes)

## Example

```
debug: fix memory leak in mpas_atm_core temperature cleanup (gfortran-11.3.0)

The temperature array in mpas_atm_core_finalize was conditionally double-
deallocated when both physics and dynamics finalize ran in the same
process, leaking ~2 GB/hour on long simulations.

Discovered on a 72-hour CONUS_12km case on Derecho with 1024 ranks.
Valgrind pointed at the second deallocate; the first had already cleared
the pointer via shared cleanup logic. Guarding the second deallocate with
`allocated()` fixes it.

Validated on the same case: memory now flat, and output passes a
bit-for-bit comparison against the baseline.
```

## A few more tips

- Give every commit a message that describes it; "Fix bug" leaves the
  reader guessing which bug.
- Keep unrelated changes in separate commits, so each one can be
  reviewed, reverted or cherry-picked on its own.
- Leave authorship to git rather than adding comments like
  `! Modified by ABC on …` in the code.
