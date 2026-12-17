# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one real structure: g1 and g3 are dependent on each other, and the dependence held on held-out data. The survey did not detect any link of cat, int, g2 or logn to the other columns, and it found no row-order structure. The S7 result, which sorts by g1 alone, did not hold up on held-out data. The logn result is probably just the g1-g3 link carried along.

## Confirmed (4)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than when g3 is shuffled. So g3 is linked to at least one other column. The g1 link is the likely cause.

- origin: survey
- exploration: 151.7 bits saved, p = 1.53e-29
- held-out: 84.2 bits saved, z = 5.69, p = 1.26e-08 (threshold 2.00e-03)

### S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the g1 column becomes much more compressible than with a shuffled g3. g1 and g3 are therefore clearly dependent. This held on the held-out data.

- origin: survey
- exploration: 241.3 bits saved, p < 1e-300
- held-out: 92.2 bits saved, z = 16.10, p = 2.49e-58 (threshold 2.00e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

The g1-g3 dependence also shows from the other direction. Ordering by g1 makes g3 more compressible than a shuffled g1 does. The link is weaker in this direction, but it held on the held-out data.

- origin: focused
- exploration: 171.8 bits saved, p = 1.35e-124
- held-out: 31.5 bits saved, z = 5.19, p = 2.13e-07 (threshold 2.00e-03)

### F28: sort_by(bins=8,by=['g3'],keep=['g1', 'logn']) | permute_columns(cols=['g1', 'logn'])

Binning by g3 and keeping g1 and logn together compresses better than shuffling those two columns as a block. This is probably the g1-g3 link again. The test does not show that logn adds anything of its own.

- origin: focused
- exploration: 134.1 bits saved, p = 5.20e-84
- held-out: 24.9 bits saved, z = 4.50, p = 6.67e-06 (threshold 2.00e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.62e-01)
