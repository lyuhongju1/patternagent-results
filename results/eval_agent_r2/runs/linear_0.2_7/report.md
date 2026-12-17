# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. In the exploration part, g3 looked linked to g1, and g3 looked structured when the rows were sorted by it. On the held-out part these effects were much weaker and did not pass the confirmation threshold. They point the same way, so a weak real link between g1 and g3 is possible, but this data does not establish it. The other columns (cat, g2, int, logn) showed no reliable structure or links, and row order showed none either.

## Confirmed (0)

## Failed confirmation (3)

- S5: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.22e-02)
- S14: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.63e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_columns(cols=['g1']) (held-out p = 6.99e-02)
