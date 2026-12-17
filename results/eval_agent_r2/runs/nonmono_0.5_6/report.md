# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a reliable link between g1 and g3, and a two-group structure involving g3 that carries over to g1 and possibly others. It shows no link of g2 with g1 or g3. Row order, int, cat and logn showed no clear structure on their own. The g3 sorting result alone was not confirmed on held-out data.

## Confirmed (3)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, the g3 column becomes more compressible than when g1 is shuffled. g1 and g3 are therefore related.

- origin: survey
- exploration: 65.4 bits saved, p = 4.08e-33
- held-out: 40.0 bits saved, z = 3.08, p = 2.06e-03 (threshold 2.50e-03)

### S24: cluster(k=2,keep=['int', 'g2', 'g1'],on=['logn', 'cat', 'g3']) | permute_columns(cols=['logn', 'cat', 'g3'])

Grouping rows into two clusters based on logn, cat and g3 gives groups in which int, g2 and g1 compress better than when those columns are shuffled against the grouping. This suggests two loose subgroups. It is probably driven mainly by the g3–g1 link, and the data does not show which column drives it.

- origin: survey
- exploration: 51.6 bits saved, p = 3.72e-08
- held-out: 44.1 bits saved, z = 3.94, p = 8.25e-05 (threshold 2.50e-03)

### F29: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the g1 column becomes more compressible than when g3 is shuffled. This confirms the g1–g3 link from the other direction.

- origin: focused
- exploration: 110.7 bits saved, p = 5.55e-54
- held-out: 27.8 bits saved, z = 5.59, p = 2.24e-08 (threshold 2.50e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
