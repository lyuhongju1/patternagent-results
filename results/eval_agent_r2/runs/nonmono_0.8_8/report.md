# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed relationship: g1 and g3 are dependent, and it held in both directions on held-out data. A cluster-based finding is probably a side effect of it. The tests found no confirmed link involving g2, int, cat or logn, and no row-order structure. The sort-by-g1 test on its own did not hold up on held-out data. The tests don't show the exact form of the g1–g3 relationship, such as whether it is a trend or a change in spread.

## Confirmed (5)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is linked to at least one other column. The next findings point to g1 as that column.

- origin: survey
- exploration: 284.6 bits saved, p = 3.69e-37
- held-out: 89.5 bits saved, z = 4.93, p = 8.15e-07 (threshold 1.67e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, neighbouring g1 values are similar. Shuffling g3 destroys this. So g1 changes smoothly with g3.

- origin: survey
- exploration: 228.7 bits saved, p = 2.10e-276
- held-out: 82.4 bits saved, z = 15.98, p = 1.78e-57 (threshold 1.67e-03)

### S25: cluster(k=4,keep=['g2', 'cat', 'g1'],on=['g3', 'int', 'logn']) | permute_columns(cols=['g3', 'int', 'logn'])

Grouping rows by similarity in g3, int and logn gives groups that compress better in g2, cat and g1 than shuffled groupings do. The effect is weaker than the direct g3–g1 link. It is probably driven by g3 and g1 and not by a separate structure.

- origin: survey
- exploration: 84.4 bits saved, p = 6.75e-05
- held-out: 48.8 bits saved, z = 3.79, p = 1.50e-04 (threshold 1.67e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Ordering rows by g1 shows that g3 values near each other go with similar g1 values. This confirms the g1–g3 link from the other direction, though it is weaker.

- origin: focused
- exploration: 116.8 bits saved, p = 8.04e-69
- held-out: 18.4 bits saved, z = 3.82, p = 1.34e-04 (threshold 1.67e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

Shuffling g1 while rows are ordered by g3 removes the smooth g1 pattern. This confirms a real dependence between g1 and g3.

- origin: focused
- exploration: 227.8 bits saved, p < 1e-300
- held-out: 81.1 bits saved, z = 15.29, p = 9.07e-53 (threshold 1.67e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.34e-02)
