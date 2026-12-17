# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data contains one confirmed pattern: g1 and g3 are dependent on each other, and this held on the held-out data in both directions. I did not establish the shape of the relationship, for example whether it is linear. The row order, int, cat, g2 and logn showed no confirmed structure. The weaker single-column sort results did not hold up on the held-out data, and the cluster lead was not confirmed.

## Confirmed (3)

### S16: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 column becomes smoother and compresses better than when g1 is shuffled. g1 and g3 are linked, and the link held on the held-out data.

- origin: survey
- exploration: 156.8 bits saved, p = 1.24e-121
- held-out: 61.0 bits saved, z = 4.14, p = 3.44e-05 (threshold 2.00e-03)

### F27: sort_by(bins=20,by=['g1'],keep=['g3']) | permute_column(col=g3)

Using coarser bins on g1 and shuffling g3 instead, g3 still follows g1. This confirms the g1-g3 relationship from the other side of the shuffle, and it held on the held-out data.

- origin: focused
- exploration: 155.9 bits saved, p = 5.21e-118
- held-out: 58.8 bits saved, z = 4.12, p = 3.83e-05 (threshold 2.00e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

When rows are ordered by g3, g1 becomes more predictable than when g1 is shuffled. The g1-g3 dependence therefore shows in both directions, and it held on the held-out data.

- origin: focused
- exploration: 233.6 bits saved, p < 1e-300
- held-out: 67.5 bits saved, z = 12.84, p = 9.43e-38 (threshold 2.00e-03)

## Failed confirmation (2)

- S3: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
