# Pull Requests & Review

## Opening a PR

Before you open a PR, check that:

- The feature or fix is complete.
- You've tested the change and can describe how — see [Testing](testing.md).
- The User's Guide is updated if you changed namelist options, stream
  defaults, or build flags.

## Description template

```markdown
## Summary
What this PR changes, in 2–3 sentences.

## Type
- [ ] Bug fix · [ ] Feature · [ ] Performance · [ ] Docs · [ ] Refactor

## Testing
- [ ] Tests you ran, and how you know the change is correct
- [ ] Performance numbers attached (if optimization)

## Related issues
Closes #NNN
```

If you add namelist or output changes, list the new group/option names
and their defaults; downstream users search for exactly these.

## Reviewing

When you review, look at:

- **Correctness** — logic matches stated intent? Edge cases? Units?
- **Tests** — does the test actually exercise the change? Could it pass
  even if the change were reverted?
- **Integration** — does it break Registry parsing, default streams, or
  existing namelist defaults?
- **Documentation** — public interfaces have FORD docstrings; namelist
  additions are reflected in the User's Guide PR or issue.

Specific comments are the most helpful: quote the line and suggest a
change. Keep "blocking" for correctness and test gaps, and label style
nits as nits so the author knows what is optional.

## After review

Reply to each comment, either with a code change or a short explanation
of why the existing approach works. Push review fixes as separate,
descriptive commits rather than one "address comments" commit, so
reviewers can see what changed since their last look. Force-push only
when rebasing onto a moved `develop`, and leave a note on the PR when
you do.
