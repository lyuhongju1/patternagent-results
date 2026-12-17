# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one clear relationship: g1 and g3 are strongly linked, and the link was confirmed on held-out data. The grouping result on g3, int and logn is probably the same link seen differently. Not confirmed: any link of g2, cat, int or logn to the other columns, any row-order structure, and the g1-only sorting result, which failed on held-out data.

## Confirmed (4)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table more compressible than when g3 is shuffled. g3 is linked to at least one other column, and the g1 link below is the likely source.

- origin: survey
- exploration: 284.6 bits saved, p = 3.69e-37
- held-out: 89.5 bits saved, z = 4.93, p = 8.15e-07 (threshold 2.00e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are sorted by g3, g1 becomes much more regular. The g3-to-g1 link is strong and was confirmed on held-out data.

- origin: survey
- exploration: 228.7 bits saved, p = 2.10e-276
- held-out: 82.4 bits saved, z = 15.98, p = 1.78e-57 (threshold 2.00e-03)

### S25: cluster(k=4,keep=['g2', 'cat', 'g1'],on=['g3', 'int', 'logn']) | permute_columns(cols=['g3', 'int', 'logn'])

Grouping rows by similarity in g3, int and logn gives groups in which the other columns compress better than under a shuffle. This is a weaker effect. It is probably carried by g3 and its link to g1, not by int or logn.

- origin: survey
- exploration: 84.4 bits saved, p = 6.75e-05
- held-out: 48.8 bits saved, z = 3.79, p = 1.50e-04 (threshold 2.00e-03)

### F27: select(cols=['g3', 'g1']) > sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

Using only g3 and g1, sorting by g3 still makes g1 compress far better than a shuffled g1. This confirms a direct g3-g1 relationship on its own, with no other column involved.

- origin: focused
- exploration: 225.9 bits saved, p < 1e-300
- held-out: 81.7 bits saved, z = 15.27, p = 1.21e-52 (threshold 2.00e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.34e-02)
