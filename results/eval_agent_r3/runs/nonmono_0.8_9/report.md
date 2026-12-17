# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is a dependence between g1 and g3, which held on held-out data. The sort-only checks and the check that conditioned on cat did not confirm on their own. The data show no confirmed structure in g2, logn, int or cat, and none in row order. I did not establish the shape of the g1-g3 link, whether linear or not, and I did not rule out weaker effects.

## Confirmed (2)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 column becomes much more compressible than it does after g1 is shuffled. So g3 values are tied to g1 values, and this held on the held-out data.

- origin: survey
- exploration: 209.7 bits saved, p = 1.29e-216
- held-out: 31.2 bits saved, z = 5.32, p = 1.06e-07 (threshold 2.00e-03)

### F27: select(cols=['g1', 'g3']) > sort_by(bins=20,by=['g1'],keep=['g3']) | permute_columns(cols=['g3'])

Using only g1 and g3, ordering by g1 (coarsely binned) leaves g3 compressing better than when g3 is shuffled against g1. This confirms the g1-g3 association and shows it does not depend on the other columns. It held on the held-out data.

- origin: focused
- exploration: 209.9 bits saved, p = 9.67e-229
- held-out: 32.4 bits saved, z = 5.97, p = 2.40e-09 (threshold 2.00e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- F28: sort_by(bins=4,by=['cat', 'g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
