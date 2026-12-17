# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: a link between g1 and g3. The two confirmed findings are the same link tested from each side. The pair showed no link to the other columns, and row order showed no structure. The survey results for the single columns g1 and g3 sorted alone did not hold on held-out data. Links involving cat, int, g2 and logn were weak or absent, so I do not claim any.

## Confirmed (2)

### S16: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

g1 and g3 are linked. When rows are ordered by g1, the g3 column becomes much more compressible than it is after g1 is shuffled. This held on the held-out data.

- origin: survey
- exploration: 156.8 bits saved, p = 1.24e-121
- held-out: 61.0 bits saved, z = 4.14, p = 3.44e-05 (threshold 2.50e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

The same g1-g3 link seen from the other side. With rows ordered by g1, the g3 values follow a smooth pattern that a shuffled g3 does not. This held on the held-out data.

- origin: focused
- exploration: 157.4 bits saved, p = 3.76e-165
- held-out: 56.7 bits saved, z = 4.15, p = 3.39e-05 (threshold 2.50e-03)

## Failed confirmation (2)

- S3: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
