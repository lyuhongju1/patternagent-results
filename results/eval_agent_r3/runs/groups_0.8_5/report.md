# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a confirmed dependence among the continuous columns. g1 is linked to g3 and g2, and the g1-g3 link is the strongest. There is also group-like structure across g3, cat and g1 that carries into logn, int and g2. The data does not show a confirmed link between g3 and g2 on its own, since that result failed on held-out data. It shows no clear row-order structure and no clear link between logn and the other columns. The cat and int effects are weak and unconfirmed.

## Confirmed (6)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than it does after shuffling g3. So g3 is linked to the other columns, mainly g1.

- origin: survey
- exploration: 182.7 bits saved, p = 4.27e-17
- held-out: 100.2 bits saved, z = 3.30, p = 9.78e-04 (threshold 1.43e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than it does after shuffling g1. So g1 is linked to other columns, namely g3 and g2.

- origin: survey
- exploration: 140.5 bits saved, p = 2.36e-10
- held-out: 99.7 bits saved, z = 3.47, p = 5.20e-04 (threshold 1.43e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, g1 becomes more predictable from its neighbours. This shows a direct dependence between g1 and g3.

- origin: survey
- exploration: 76.6 bits saved, p = 1.72e-33
- held-out: 28.7 bits saved, z = 4.80, p = 1.56e-06 (threshold 1.43e-03)

### S22: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

When rows are ordered by g1, g2 becomes more predictable from its neighbours. This shows that g2 depends on g1.

- origin: survey
- exploration: 55.3 bits saved, p = 2.45e-17
- held-out: 29.5 bits saved, z = 5.26, p = 1.46e-07 (threshold 1.43e-03)

### S23: cluster(k=2,keep=['logn', 'int', 'g2'],on=['g3', 'cat', 'g1']) | permute_columns(cols=['g3', 'cat', 'g1'])

Grouping rows by similarity in g3, cat and g1 gives groups that also differ in logn, int and g2. So there is group-like structure tied to those three columns, and it carries over to the other three.

- origin: survey
- exploration: 98.3 bits saved, p = 5.93e-08
- held-out: 59.1 bits saved, z = 4.08, p = 4.54e-05 (threshold 1.43e-03)

### F29: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are ordered by g1, g3 becomes more predictable from its neighbours. This confirms a direct g1 to g3 dependence.

- origin: focused
- exploration: 53.4 bits saved, p = 5.24e-14
- held-out: 34.7 bits saved, z = 6.69, p = 2.23e-11 (threshold 1.43e-03)

## Failed confirmation (1)

- S12: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 6.15e-01)
