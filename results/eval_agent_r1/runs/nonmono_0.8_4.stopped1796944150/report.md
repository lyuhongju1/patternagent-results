# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure, a dependence between g1 and g3. It appears only after sorting by one of them, so it is likely nonlinear or a variance relation. The unsorted pair showed no gain against full shuffling. The other columns (cat, int, logn, g2) showed no confirmed links to anything or to row order. The earlier sign that g1 alone compresses better when sorted did not hold on held-out data.

## Confirmed (3)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than it does when g3 is shuffled. g3 is tied to at least one other column, so its values carry information about the rest of each row.

- origin: survey
- exploration: 151.7 bits saved, p = 1.53e-29
- held-out: 84.2 bits saved, z = 5.69, p = 1.26e-08 (threshold 2.50e-03)

### S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the neighbouring g1 values are more alike than chance. This means g1 depends on g3. The link appears only after sorting, so it is probably not a simple straight-line relation.

- origin: survey
- exploration: 241.3 bits saved, p < 1e-300
- held-out: 92.2 bits saved, z = 16.10, p = 2.49e-58 (threshold 2.50e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Ordering rows by g1 makes g3 more predictable than when g1 is shuffled. This is the same g1–g3 link seen from the other side, and it held on the held-out data.

- origin: focused
- exploration: 171.8 bits saved, p = 1.35e-124
- held-out: 31.5 bits saved, z = 5.19, p = 2.13e-07 (threshold 2.50e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.62e-01)
