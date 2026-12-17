# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one real pattern: g1 and g3 are linked, and the link was confirmed from both sort directions on held-out data. The tests found no link between g2 and the pair. They also found no row-order structure and no cat, int or logn structure. The cluster-based result and the sort-by-g1 table-wide result did not replicate. The data does not show what form the g1-g3 link takes, for example linear or nonlinear.

## Confirmed (3)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table compress better than when g3 is shuffled against the other columns. So g3 is tied to at least one other column, and the held-out data shows the same.

- origin: survey
- exploration: 162.0 bits saved, p = 3.11e-25
- held-out: 88.7 bits saved, z = 5.61, p = 1.99e-08 (threshold 2.00e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are sorted by g3, the neighbouring g1 values become smooth and predictable. g1 and g3 are therefore linked, and the link holds in the held-out data.

- origin: survey
- exploration: 259.4 bits saved, p < 1e-300
- held-out: 82.6 bits saved, z = 13.36, p = 1.05e-40 (threshold 2.00e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

The link also shows from the other direction. Sorted by g1, the g3 values line up and compress better than shuffled g3. This supports a genuine g1-g3 relationship, and it replicated on held-out data.

- origin: focused
- exploration: 176.0 bits saved, p = 2.30e-224
- held-out: 29.6 bits saved, z = 5.89, p = 3.83e-09 (threshold 2.00e-03)

## Failed confirmation (2)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S25: cluster(k=4,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.95e-01)
