# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: a link between g1 and g3. Two related survey results did not hold on the held-out data. We found no evidence that g2, cat, int or logn depend on the other columns, and no evidence of structure in the row order. The tests did not characterize the form of the g1-g3 link.

## Confirmed (1)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, g1 follows a pattern that disappears when g3 is shuffled, and the pattern held on the held-out data. The test doesn't show the shape of the link. It may be nonlinear.

- origin: focused
- exploration: 94.5 bits saved, p = 1.98e-47
- held-out: 42.2 bits saved, z = 7.78, p = 7.01e-15 (threshold 3.33e-03)

## Failed confirmation (2)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.86e-01)
- S18: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.15e-01)
