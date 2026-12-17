# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one real structure: cat is linked to g3, since the categories differ in typical g3 level. The cluster result appears to be the same link seen another way. The data shows no row-order structure, no link between cat and logn, and no link between g2 and g3. It also shows no confirmed link for g1, g2, logn or int. The four-cluster results did not hold on held-out data.

## Confirmed (4)

### S4: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by cat makes the table compress better than when cat is shuffled. So cat is linked to one or more of the other columns. The follow-up tests point to g3 as the partner.

- origin: survey
- exploration: 262.1 bits saved, p = 3.22e-24
- held-out: 145.8 bits saved, z = 8.91, p = 5.25e-19 (threshold 1.67e-03)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 makes the table compress better than when g3 is shuffled. g3 is therefore linked to other columns, most plausibly cat. It is not linked to g2.

- origin: survey
- exploration: 228.5 bits saved, p = 2.27e-21
- held-out: 89.1 bits saved, z = 4.64, p = 3.50e-06 (threshold 1.67e-03)

### S19: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Within each cat group, g3 values are similar, and group membership shifts g3. This is the clearest result: the categories differ in their typical g3 level.

- origin: survey
- exploration: 159.3 bits saved, p = 7.86e-130
- held-out: 79.2 bits saved, z = 13.27, p = 3.48e-40 (threshold 1.67e-03)

### S24: cluster(k=2,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3'])

Splitting rows into two clusters on logn, g2 and g3 gives groups that also separate g1, cat and int. Follow-up tests suggest this comes from g3 and its link to cat. logn and g2 alone gave no such grouping.

- origin: survey
- exploration: 141.1 bits saved, p = 3.17e-35
- held-out: 50.7 bits saved, z = 4.96, p = 7.05e-07 (threshold 1.67e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['logn', 'g2', 'g3'],on=['g1', 'cat', 'int']) | permute_columns(cols=['g1', 'cat', 'int']) (held-out p = 5.54e-01)
- S26: cluster(k=4,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3']) (held-out p = 2.85e-01)
