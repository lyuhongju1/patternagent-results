# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed result is a dependence between g1 and g3. Two other survey candidates did not hold on held-out data. No evidence was found for row-order structure or for links involving cat, int, logn or g2.

## Confirmed (1)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are sorted by g3, the g1 values follow a pattern that breaks when g3 is shuffled. The link held on the held-out data. The test doesn't show whether the relation is linear or takes some other shape.

- origin: focused
- exploration: 94.5 bits saved, p = 1.98e-47
- held-out: 42.2 bits saved, z = 7.78, p = 7.01e-15 (threshold 3.33e-03)

## Failed confirmation (2)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.86e-01)
- S18: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.15e-01)
