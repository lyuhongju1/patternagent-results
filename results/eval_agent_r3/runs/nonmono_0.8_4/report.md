# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a link between g1 and g3 that holds on held-out data. It appears whichever column is sorted and whichever is shuffled. The other columns (cat, int, logn, g2) and the row order showed no reliable structure. One g1-sorted survey result did not hold on held-out data. I did not pin down the exact form of the g1-g3 relationship, such as linear versus variance-based.

## Confirmed (4)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting the table by g3 makes the whole table compress better than when g3 is shuffled against the other columns. So g3 is tied to at least one other column, and the g1 findings point to that column being g1.

- origin: survey
- exploration: 151.7 bits saved, p = 1.53e-29
- held-out: 84.2 bits saved, z = 5.69, p = 1.26e-08 (threshold 2.00e-03)

### S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 makes g1 much more predictable than when g3 is shuffled. Neighbouring g3 values come with similar g1 values, so the two columns are linked.

- origin: survey
- exploration: 241.3 bits saved, p < 1e-300
- held-out: 92.2 bits saved, z = 16.10, p = 2.49e-58 (threshold 2.00e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Ordering rows by g1 makes g3 more predictable than when g1 is shuffled. The link between g1 and g3 therefore shows up from both sides, though more weakly from the g1 side.

- origin: focused
- exploration: 171.8 bits saved, p = 1.35e-124
- held-out: 31.5 bits saved, z = 5.19, p = 2.13e-07 (threshold 2.00e-03)

### F28: sort_by(bins=8,by=['g3'],keep=['g1']) | permute_column(col=g1)

Grouping rows into a few coarse bands of g3 still makes g1 compress much better than when g1 is shuffled. The dependence is broad and does not need fine ordering, so it looks like a smooth or banded relationship between g1 and g3.

- origin: focused
- exploration: 241.3 bits saved, p = 1.82e-282
- held-out: 92.1 bits saved, z = 16.92, p = 3.03e-64 (threshold 2.00e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.62e-01)
