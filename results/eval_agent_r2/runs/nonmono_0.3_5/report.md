# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate, a link between g1 and g3, looked strong in the exploration part. It did not hold on the held-out part, where the savings were small and not significant. The rest of the survey and focused tests (row order, cat, int, logn, g2) showed nothing distinguishable from noise. The data shows no reliable structure beyond the marginal distributions. A weak g1–g3 link remains possible but is unconfirmed.

## Confirmed (0)

## Failed confirmation (1)

- F29: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 8.15e-02)
