# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: a dependence between g1 and g3, found in both directions and holding on held-out data. The test found no link of g2, logn, int or cat to g1 or g3, and no structure in row order. The cluster-based result did not hold on held-out data. The sort-by-g1 result for the whole table did not hold up either. I did not test whether the g1-g3 link is linear or nonlinear.

## Confirmed (3)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

When rows are ordered by g3, the table as a whole compresses better than when g3 is shuffled. g3 is tied to the other columns. The g1 link accounts for this, since g3's links to the other columns were not found.

- origin: survey
- exploration: 162.0 bits saved, p = 3.11e-25
- held-out: 88.7 bits saved, z = 5.61, p = 1.99e-08 (threshold 2.00e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 makes g1 smooth and easier to compress. Neighbouring g3 values come with similar g1 values, so g1 depends on g3.

- origin: survey
- exploration: 259.4 bits saved, p < 1e-300
- held-out: 82.6 bits saved, z = 13.36, p = 1.05e-40 (threshold 2.00e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Ordering rows by g1 makes g3 smooth and easier to compress. The g1-g3 link therefore shows from both sides.

- origin: focused
- exploration: 175.2 bits saved, p = 8.46e-153
- held-out: 76.8 bits saved, z = 5.15, p = 2.64e-07 (threshold 2.00e-03)

## Failed confirmation (2)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S25: cluster(k=4,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.95e-01)
