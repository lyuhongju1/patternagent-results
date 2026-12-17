# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate, a link between g1 and the category column, looked promising in the exploration data. It did not hold up on the held-out data, so it may be chance. The other tests showed no row-order structure, no cluster structure and no other links between columns. The data looks consistent with independent columns, though weak effects could be missed.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['g1'],keep=['cat']) | permute_column(col=g1) (held-out p = 1.23e-01)
