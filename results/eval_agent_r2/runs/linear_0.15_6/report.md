# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. A possible link between g1 and g3 looked strong in the exploration part. On the held-out part it did not reach the required significance in any of the three tests. The held-out savings were small and pointed the same way, so a weak real link is possible. This data does not establish one. The other columns (g2, logn, int, cat) and the row order showed no reliable structure.

## Confirmed (0)

## Failed confirmation (3)

- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.46e-01)
- F27: sort_by(bins=4,by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.81e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.41e-02)
