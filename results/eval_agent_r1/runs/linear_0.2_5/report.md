# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. A link between g1 and g3 looked promising in the exploration part, but it did not hold on the held-out part. The held-out results did not reach significance, so it may have been chance or too weak to detect. The other columns (g2, cat, logn, int) and the row order showed no reliable structure. The data is consistent with independent columns, but weak effects cannot be ruled out.

## Confirmed (0)

## Failed confirmation (3)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.92e-01)
- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.00e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_all (held-out p = 3.69e-01)
