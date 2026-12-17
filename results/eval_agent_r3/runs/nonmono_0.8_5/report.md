# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data show one confirmed relationship: g1 and g3 are linked, and the link holds in both directions. The confirmed cluster result most likely comes from the same link. The data show no clear structure in row order. They show no clear links involving logn, cat, int or g2. The sort-by-g1 test alone did not hold up on the held-out part.

## Confirmed (5)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than when g3 is shuffled. g3 is tied to at least one other column, and the later tests point to g1.

- origin: survey
- exploration: 278.0 bits saved, p = 2.48e-33
- held-out: 66.2 bits saved, z = 4.12, p = 3.73e-05 (threshold 1.67e-03)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting by g1 makes g3 compress better than when g1 is shuffled. g1 and g3 move together.

- origin: survey
- exploration: 170.3 bits saved, p = 1.28e-119
- held-out: 31.4 bits saved, z = 6.20, p = 5.47e-10 (threshold 1.67e-03)

### S26: cluster(k=4,keep=['logn', 'int', 'g1'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows by similarity in cat, g2 and g3 gives groups that make logn, int and g1 compress better than shuffled data. The likely cause is the g3 and g1 link. A separate effect from cat or g2 was not shown.

- origin: survey
- exploration: 92.7 bits saved, p = 1.01e-07
- held-out: 52.6 bits saved, z = 4.27, p = 1.96e-05 (threshold 1.67e-03)

### F27: sort_by(bins=20,by=['g1'],keep=['g3']) | permute_column(col=g3)

Sorting by g1 in coarse bands and then shuffling g3 loses compression. This confirms that g3 depends on g1.

- origin: focused
- exploration: 171.7 bits saved, p = 1.22e-190
- held-out: 31.8 bits saved, z = 6.64, p = 3.22e-11 (threshold 1.67e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

Sorting by g3 makes g1 compress better than when g1 is shuffled. The g1 and g3 link therefore holds in both directions.

- origin: focused
- exploration: 202.1 bits saved, p = 9.97e-252
- held-out: 83.7 bits saved, z = 15.56, p = 1.30e-54 (threshold 1.67e-03)

## Failed confirmation (1)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.08e-02)
