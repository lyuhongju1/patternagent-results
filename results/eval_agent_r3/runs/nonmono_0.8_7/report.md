# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed pattern: g1 and g3 are linked, and the link shows whichever column is used to sort. The tests did not establish the shape of the link, for example whether it is linear. The single-column sort results (S3, S7) did not hold in the held-out data. I found no confirmed structure in row order, in int, in cat, in g2 or in logn. A weak hint that the continuous columns form clusters was not followed up, so it is not established.

## Confirmed (3)

### S16: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 column becomes more compressible than it does after g1 is shuffled. So g3 depends on g1, and the link held in the held-out data.

- origin: survey
- exploration: 156.8 bits saved, p = 1.24e-121
- held-out: 61.0 bits saved, z = 4.14, p = 3.44e-05 (threshold 2.00e-03)

### F27: select(cols=['g1', 'g3']) > sort_by(bins=20,by=['g1'],keep=['g3']) | permute_column(col=g3)

With only g1 and g3 kept and rows grouped by g1 into coarse bins, shuffling g3 destroys the compressibility. So g3 values track g1, and this held in the held-out data.

- origin: focused
- exploration: 157.3 bits saved, p = 3.14e-106
- held-out: 57.4 bits saved, z = 3.21, p = 1.32e-03 (threshold 2.00e-03)

### F28: select(cols=['g1', 'g3']) > sort_by(bins=20,by=['g3'],keep=['g1']) | permute_column(col=g1)

With only g1 and g3 kept and rows grouped by g3 into coarse bins, shuffling g1 destroys the compressibility. So the link between g1 and g3 shows in the other direction too, and it held in the held-out data.

- origin: focused
- exploration: 235.0 bits saved, p = 7.02e-226
- held-out: 67.4 bits saved, z = 11.32, p = 1.02e-29 (threshold 2.00e-03)

## Failed confirmation (2)

- S3: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
