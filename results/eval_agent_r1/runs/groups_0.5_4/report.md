# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. A link between g1 and g3 stood out in exploration and was seen in both directions. On the held-out part it pointed the same way but did not reach the required threshold, so it remains a suggestion and not a finding. The other columns (logn, g2, cat, int) and the row order showed no reliable structure. The data may be mostly noise, with at most a weak g1-g3 relation that more data could settle.

## Confirmed (0)

## Failed confirmation (3)

- S15: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 6.62e-02)
