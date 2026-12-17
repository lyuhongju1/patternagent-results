# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a reliable relationship between g1 and g3, which held on the held-out data and was visible from both directions. A cluster finding is probably a side effect of the same link. There was no evidence of row-order structure. g2, cat, int and logn showed no reliable links to other columns. The g1 sort alone did not confirm. I did not characterise the shape of the g1-g3 relationship, and I cannot rule out weak effects that these tests could not detect.

## Confirmed (5)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than shuffling g3 does. This means g3 is linked to at least one other column. The g1 link accounts for it.

- origin: survey
- exploration: 284.6 bits saved, p = 3.69e-37
- held-out: 89.5 bits saved, z = 4.93, p = 8.15e-07 (threshold 1.67e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are sorted by g3, neighbouring g1 values are similar. Shuffling g3 destroys this, so g1 and g3 are related.

- origin: survey
- exploration: 228.7 bits saved, p = 2.10e-276
- held-out: 82.4 bits saved, z = 15.98, p = 1.78e-57 (threshold 1.67e-03)

### S25: cluster(k=4,keep=['g2', 'cat', 'g1'],on=['g3', 'int', 'logn']) | permute_columns(cols=['g3', 'int', 'logn'])

Grouping rows into clusters by g3, int and logn gives groups in which g2, cat and g1 are more predictable than chance. This is probably driven by g3's link to g1, so it is not clearly separate evidence of other structure.

- origin: survey
- exploration: 84.4 bits saved, p = 6.75e-05
- held-out: 48.8 bits saved, z = 3.79, p = 1.50e-04 (threshold 1.67e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

Seen from the other side, sorting by g1 leaves g3 values that are more regular than a shuffled g3. The g1-g3 link holds in both directions.

- origin: focused
- exploration: 117.9 bits saved, p = 7.10e-88
- held-out: 62.5 bits saved, z = 4.07, p = 4.77e-05 (threshold 1.67e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

The same g1-g3 relationship appears when g1 is the column shuffled. Sorted by g3, the g1 values follow a smooth pattern that a shuffled g1 lacks.

- origin: focused
- exploration: 227.8 bits saved, p < 1e-300
- held-out: 81.1 bits saved, z = 15.29, p = 9.07e-53 (threshold 1.67e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.34e-02)
