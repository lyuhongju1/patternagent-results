# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, g3 looked linked to g1, but that did not hold on the held-out part. The held-out results pointed the same way but were not strong enough to count. I can't tell whether the g1–g3 link is real but weak or a chance result in the exploration data. The other columns (g2, logn, int, cat) and the row order showed no reliable structure.

## Confirmed (0)

## Failed confirmation (4)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.15e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 6.53e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- F28: sort_by(by=['g1'],keep=['g2', 'g3']) | permute_columns(cols=['g2', 'g3']) (held-out p = 4.92e-01)
