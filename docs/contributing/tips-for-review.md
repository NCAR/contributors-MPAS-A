# Tips for a Smooth Review

A few habits that make PRs quicker to review and easier to merge.

## In the code

**Use comments to explain why.** The code already shows what it does, so a
comment is most useful when it gives the reason, an assumption, or a
reference.

```fortran
! Limit es to 99% of air pressure so qs stays finite near the model top
! (same limit as WSM6).
es = min(es, 0.99_RKIND * p)
```

**Let git record authorship.** `git log` and `git blame` already show who
changed each line and when, so there's no need for `! Modified by ...`
comments.

**Name your constants** with `mpas_constants` or a module parameter; see
[Magic numbers](standards.md#magic-numbers).

**Fix compiler warnings as they appear.** They usually point at a real
problem, and a clean build makes new warnings easy to spot.

**Keep reformatting separate from logic changes.** A diff that contains
only the logic change shows reviewers exactly what changed. If some code
needs reformatting, put it in its own commit or PR.

## In Git

**Work on a topic branch** and open a PR, rather than committing directly
to `master` or `develop`.

**Write commit messages that will still make sense later.** A subject like
"fix" or "update" won't help someone reading `git log` in six months;
see [Commit Messages](commits.md).

**Force-push only to your own topic branch,** and only before substantive
review has started.

## In review

**Describe your PR.** A short summary of the problem, what you changed and
how you tested it lets reviewers start on the code right away.

**Reply to each review comment.** Either make the change or explain why
the current approach works; either one moves the discussion forward.
"It's fine" or "that's how it's always worked" on its own doesn't give
the reviewer enough to go on.

**Profile before optimizing.** Optimization pays off where the time is
actually spent. A `!$acc parallel loop` around a 3-iteration loop adds
code to maintain without a measurable speedup.

**Test small changes too.** Small changes are where silent regressions
tend to hide, and a quick test is usually cheap.
