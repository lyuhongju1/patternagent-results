# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a dependence between g1 and g3, and g1 is linked to the rest of the table, probably through g3. Two other versions of the g1–g3 test did not hold on the held-out part, so the evidence for that link is weaker than the exploration alone suggested. The tests found no reliable structure in g2, logn, cat or int, and none along the row order. The tests did not establish the shape of the g1–g3 relationship.

## Confirmed (2)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

With rows ordered by g1, the table compresses better than when g1 is shuffled. So g1 is linked to at least one of the other columns. This test does not say which one.

- origin: survey
- exploration: 88.2 bits saved, p = 2.68e-05
- held-out: 54.9 bits saved, z = 3.34, p = 8.35e-04 (threshold 2.50e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

With rows ordered by g3, the neighbouring g1 values are more alike than when g1 is shuffled. So g1 and g3 are related. This held on the held-out data.

- origin: focused
- exploration: 67.4 bits saved, p = 6.28e-38
- held-out: 24.7 bits saved, z = 4.48, p = 7.62e-06 (threshold 2.50e-03)

## Failed confirmation (2)

- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 2.46e-01)
