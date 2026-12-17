# Pattern report (table)

Tests run on the exploration part: 34 (26 survey, 8 focused). Candidate threshold p < 2.94e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: g1, g2 and g3 are jointly dependent. Clusters formed on g3 and g2 organize g1's values, and the link survives shuffling either g1 or g2 alone. It was confirmed on held-out data. The broader pattern that also involved logn, int and cat did not confirm. The data gives no confirmed evidence for links involving logn, int, cat or row order. The form of the g1/g2/g3 relationship (for example nonlinear or variance-based) was not pinned down.

## Confirmed (3)

### F31: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Rows grouped by similarity in g3 and g2 have more predictable g1 values than when g3 and g2 are shuffled together. g1 is tied to the joint g3/g2 pattern. This held on the held-out data.

- origin: focused
- exploration: 325.3 bits saved, p < 1e-300
- held-out: 105.9 bits saved, z = 21.72, p = 1.25e-104 (threshold 2.00e-03)

### F33: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_column(col=g2)

Shuffling g2 alone destroys the grouping advantage seen for g1 when rows are clustered on g3 and g2. So g2's row-by-row alignment with g3 and g1 matters. This held on the held-out data.

- origin: focused
- exploration: 326.8 bits saved, p < 1e-300
- held-out: 104.3 bits saved, z = 20.36, p = 3.42e-92 (threshold 2.00e-03)

### F34: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_column(col=g1)

Shuffling g1 alone removes the advantage, so g1 itself is linked to the g3/g2 clusters, beyond any g3-g2 relation. This held on the held-out data.

- origin: focused
- exploration: 326.8 bits saved, p < 1e-300
- held-out: 104.9 bits saved, z = 16.88, p = 6.28e-64 (threshold 2.00e-03)

## Failed confirmation (2)

- S26: cluster(k=4,keep=['g1', 'int', 'cat'],on=['logn', 'g3', 'g2']) | permute_columns(cols=['logn', 'g3', 'g2']) (held-out p = 2.78e-03)
- F28: cluster(k=4,keep=['g1'],on=['logn', 'g3', 'g2']) | permute_columns(cols=['logn', 'g3', 'g2']) (held-out p = 1.54e-01)
