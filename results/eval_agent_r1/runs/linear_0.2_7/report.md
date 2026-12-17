# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. A possible link between g1 and g3 showed up in exploration, but it did not hold on the held-out part at the required strictness. It stays a hint and not an established pattern. The other columns (g2, int, cat, logn) showed no reliable structure, and no row-order structure was found.

## Confirmed (0)

## Failed confirmation (3)

- S5: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.22e-02)
- S14: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.63e-02)
- F27: sort_by(bins=8,by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 6.15e-02)
