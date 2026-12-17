# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is a dependence between g1 and g3. The other candidates did not hold on held-out data, and the survey showed no clear structure in logn, cat, int, g2 or row order. I did not establish the form of the g1-g3 link, and I found no role for g2 in it.

## Confirmed (1)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. Ordering rows by g3 makes g1 compress better than it does when g3 is shuffled, and this held on the held-out data. The link is a dependence between the two columns, not a pattern in row order.

- origin: focused
- exploration: 94.5 bits saved, p = 1.98e-47
- held-out: 42.2 bits saved, z = 7.78, p = 7.01e-15 (threshold 2.50e-03)

## Failed confirmation (3)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.86e-01)
- S18: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.15e-01)
- F28: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_column(col=g1) (held-out p = 1.00e+00)
