# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed relationship: g1 and g3 are linked, so g1 varies systematically with g3. Nothing else held up. The other columns (cat, int, logn, g2) showed no link to g1 or g3 and no row-order structure. The clustering results and the sort by g1 alone did not replicate on the held-out data.

## Confirmed (3)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than when g3 is shuffled. This is expected if g3 is linked to the other columns, mainly g1.

- origin: survey
- exploration: 162.0 bits saved, p = 3.11e-25
- held-out: 88.7 bits saved, z = 5.61, p = 1.99e-08 (threshold 2.00e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are sorted by g3, the g1 column becomes much more compressible than when g3 is shuffled. So g1 varies smoothly with g3.

- origin: survey
- exploration: 259.4 bits saved, p < 1e-300
- held-out: 82.6 bits saved, z = 13.36, p = 1.05e-40 (threshold 2.00e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1'])

Shuffling g1 against the other columns destroys the compression gain from sorting by g3. This confirms a real g1-g3 dependence, and it held on the held-out data.

- origin: focused
- exploration: 259.1 bits saved, p < 1e-300
- held-out: 81.8 bits saved, z = 16.99, p = 9.87e-65 (threshold 2.00e-03)

## Failed confirmation (2)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S25: cluster(k=4,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.95e-01)
