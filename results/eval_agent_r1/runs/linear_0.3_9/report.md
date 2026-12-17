# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g1 and g3 are related. Two other candidates did not hold on the held-out data: the g3-sorted view of g1, and the joint g1/g2 view sorted by g3. No evidence was found for row-order structure, or for links involving the other columns (logn, int, cat, g2). Weak hints in the survey were not confirmed.

## Confirmed (1)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

g1 and g3 are linked. When rows are ordered by g1, the g3 values compress better than when g1 is shuffled. This held on the held-out data. The test shows that a dependence exists. It does not show its shape or direction of cause.

- origin: focused
- exploration: 31.3 bits saved, p = 2.70e-06
- held-out: 23.6 bits saved, z = 4.22, p = 2.46e-05 (threshold 3.33e-03)

## Failed confirmation (2)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.31e-01)
- F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2']) (held-out p = 3.98e-01)
