# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one robust relationship, between g1 and g3. It holds within cat groups and was confirmed on held-out data. The cluster finding probably comes from the same link. I found no evidence that g2, logn, int or cat have links of their own, and none for structure along the row order. The shape of the g1-g3 relationship was not characterised.

## Confirmed (5)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table compress better than shuffling g3 does. g3 is linked to the other columns, mainly g1.

- origin: survey
- exploration: 278.0 bits saved, p = 2.48e-33
- held-out: 66.2 bits saved, z = 4.12, p = 3.73e-05 (threshold 1.67e-03)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are sorted by g1, g3 becomes more compressible than when g1 is shuffled. g1 and g3 are linked.

- origin: survey
- exploration: 170.3 bits saved, p = 1.28e-119
- held-out: 31.4 bits saved, z = 6.20, p = 5.47e-10 (threshold 1.67e-03)

### S26: cluster(k=4,keep=['logn', 'int', 'g1'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows by similarity in cat, g2 and g3 also groups logn, int and g1 better than chance. This probably reflects the g3-g1 link carried through g3, not a separate effect.

- origin: survey
- exploration: 92.7 bits saved, p = 1.01e-07
- held-out: 52.6 bits saved, z = 4.27, p = 1.96e-05 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 makes g1 more compressible than when g3 is shuffled. This confirms the g1-g3 link from the other direction and is the strongest result.

- origin: focused
- exploration: 201.9 bits saved, p = 1.06e-209
- held-out: 83.8 bits saved, z = 16.63, p = 4.18e-62 (threshold 1.67e-03)

### F29: sort_by(by=['cat', 'g1'],keep=['g3']) | permute_column(col=g1)

The g1-g3 link persists within each cat group, so cat does not explain it.

- origin: focused
- exploration: 128.5 bits saved, p = 8.66e-16
- held-out: 70.6 bits saved, z = 4.75, p = 2.01e-06 (threshold 1.67e-03)

## Failed confirmation (1)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.08e-02)
