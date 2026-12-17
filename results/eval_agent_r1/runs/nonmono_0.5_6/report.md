# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a reproducible link between g1 and g3, visible in both directions. A cluster-based test also shows a joint link between two groups of columns, probably driven by that same g1-g3 link. No evidence was found that g2, logn, int or cat are tied to g1 or g3 in a way I could confirm, or that row order matters. The sort-by-g3 test with all columns kept did not confirm on held-out data. The form of the g1-g3 relationship (linear or not) was not characterised.

## Confirmed (3)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

g1 and g3 are linked. When rows are ordered by g1, g3 becomes more compressible than it does after g1 is shuffled. The link holds on the held-out data.

- origin: survey
- exploration: 65.4 bits saved, p = 4.08e-33
- held-out: 40.0 bits saved, z = 3.08, p = 2.06e-03 (threshold 2.50e-03)

### S24: cluster(k=2,keep=['int', 'g2', 'g1'],on=['logn', 'cat', 'g3']) | permute_columns(cols=['logn', 'cat', 'g3'])

Grouping rows into two clusters by logn, cat and g3 makes int, g2 and g1 more compressible than it does when those three columns are shuffled together. This is a joint link between the two sets of columns. It most likely comes from g3 and g1 being linked, but I did not check that this accounts for all of it.

- origin: survey
- exploration: 51.6 bits saved, p = 3.72e-08
- held-out: 44.1 bits saved, z = 3.94, p = 8.25e-05 (threshold 2.50e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

The same g1-g3 link seen from the other side. Ordering rows by g3 makes g1 more compressible than it does after g3 is shuffled. So the link is not one-directional, and it holds on held-out data.

- origin: focused
- exploration: 110.7 bits saved, p = 5.55e-54
- held-out: 27.8 bits saved, z = 5.59, p = 2.24e-08 (threshold 2.50e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
