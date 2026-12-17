# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g3 and g1 are linked, and this held on the held-out data. The reverse-direction check (sorting by g1 and looking at g3) did not hold on the held-out data, so the link is only established in the g3-to-g1 direction. Nothing else was confirmed. There was no sign of structure along the row order, and no confirmed role for cat, int, logn or g2. The nature of the link (mean shift or spread change) was not determined.

## Confirmed (2)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than when g3 is shuffled. So g3 is linked to at least one other column. The g3-g1 link is the likely source.

- origin: survey
- exploration: 152.3 bits saved, p = 1.17e-10
- held-out: 83.3 bits saved, z = 4.28, p = 1.85e-05 (threshold 3.33e-03)

### S20: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the g1 column becomes more compressible than when g3 is shuffled. So g1 and g3 are statistically linked. The test does not say whether the link is a trend in the mean or a change in spread.

- origin: survey
- exploration: 93.3 bits saved, p = 3.51e-51
- held-out: 33.1 bits saved, z = 6.80, p = 1.04e-11 (threshold 3.33e-03)

## Failed confirmation (1)

- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 6.86e-01)
