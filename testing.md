# Testing conventions

Read on demand before adding a new test to the Octez repository.

## Evaluate redundancy before adding a test

Do not add a test straight away. First run an **evaluation phase** to
decide whether the coverage you have in mind already exists, and
whether a new standalone test is the right shape at all.

1. **Locate the code under test.** Identify the exact function,
   module, or behavior your new test would exercise.

2. **Find the tests that already cover it.** Search the relevant test
   suite (unit tests near the module, `tezt/` integration tests,
   PBT/property tests) for existing cases touching the same code path.
   Look by both the symbol name and the behavior, not just file names —
   the same path is often reached indirectly.

3. **Classify what you found**, then act:
   - **Already covered** — the behavior is fully exercised by an
     existing test. Do **not** add a duplicate. Report the covering
     test to the engineer instead.
   - **Partially covered** — an existing test hits the same code path
     but misses your case (an edge case, an input class, an assertion).
     **Extend that test** (add a case, a parameter, an assertion)
     rather than writing a new one, unless doing so would overload it
     past a single clear purpose.
   - **Not covered** — add a new test. Place it beside the existing
     tests for that code and follow their setup, fixtures, and naming.

4. **Watch for redundancy across the suite.** If, while searching, you
   notice several existing tests exercising the same part of the code
   with no meaningful difference in input or assertion, flag it: they
   are candidates for consolidation into one parameterized test. Raise
   this with the engineer; do not delete or merge tests unprompted.

## Prefer extension over proliferation

A parameterized case added to an existing test is usually better than
a new near-copy: it shares setup, keeps related assertions together,
and makes the coverage boundary obvious. Split into a new test only
when the scenario has a genuinely distinct purpose, setup, or failure
mode that would make an existing test do two jobs at once.

When in doubt about whether coverage is truly equivalent, state what
you found (the covering test, what it asserts, the gap) and let the
engineer decide.
