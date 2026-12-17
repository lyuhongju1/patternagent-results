# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data show a dependence between g1 and g3, and ordering by g1 helps compression of the table. Two other versions of the g1–g3 test did not hold on the held-out part. I found no evidence of links involving g2, logn, cat or int, and none of structure in the row order. The shape of the g1–g3 link was not characterised.

## Confirmed (2)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

When rows are ordered by g1, the table compresses better than it does with g1 shuffled. This means g1 is related to the other columns. The test does not say which column or what shape the link takes.

- origin: survey
- exploration: 88.2 bits saved, p = 2.68e-05
- held-out: 54.9 bits saved, z = 3.34, p = 8.35e-04 (threshold 2.50e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

When rows are ordered by g3, the g1 column compresses better than it does with g1 shuffled. So g1 and g3 are linked: knowing one tells you something about the other. The test does not show whether the link is a straight line or some other shape.

- origin: focused
- exploration: 67.4 bits saved, p = 6.28e-38
- held-out: 24.7 bits saved, z = 4.48, p = 7.62e-06 (threshold 2.50e-03)

## Failed confirmation (2)

- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 2.46e-01)
