# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g1 and g3 are clearly dependent. g2 is linked to g1, and there is a two-group structure across g3, g1 and cat that shows up in the remaining columns. The link from g3 to g2 and the joint g3/g1 link to g2 did not hold on held-out data. logn and int showed no relationships. Row order showed no structure. The survey and focused tests did not establish what form the dependencies take (linear or not), so that is untested.

## Confirmed (5)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than it does after g3 is shuffled. So g3 is linked to the other columns. The following findings show that the link runs mainly through g1.

- origin: survey
- exploration: 182.7 bits saved, p = 4.27e-17
- held-out: 100.2 bits saved, z = 3.30, p = 9.78e-04 (threshold 1.43e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the whole table compress better than it does after g1 is shuffled. So g1 is linked to the other columns, which fits its relationship with g3 and g2.

- origin: survey
- exploration: 140.5 bits saved, p = 2.36e-10
- held-out: 99.7 bits saved, z = 3.47, p = 5.20e-04 (threshold 1.43e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows ordered by g3, the g1 column becomes more predictable. g1 and g3 are therefore dependent. This was the strongest and most consistent pattern.

- origin: survey
- exploration: 76.6 bits saved, p = 1.72e-33
- held-out: 28.7 bits saved, z = 4.80, p = 1.56e-06 (threshold 1.43e-03)

### S22: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

With rows ordered by g1, the g2 column becomes more predictable. g2 is therefore linked to g1.

- origin: survey
- exploration: 55.3 bits saved, p = 2.45e-17
- held-out: 29.5 bits saved, z = 5.26, p = 1.46e-07 (threshold 1.43e-03)

### S23: cluster(k=2,keep=['logn', 'int', 'g2'],on=['g3', 'cat', 'g1']) | permute_columns(cols=['g3', 'cat', 'g1'])

Grouping rows into two clusters based on g3, cat and g1 gives groups in which the other columns (logn, int, g2) compress better than under a shuffle. The data seems to have two regimes, defined by g3, g1 and possibly cat. Within them the other columns behave differently, probably mostly through g2.

- origin: survey
- exploration: 98.3 bits saved, p = 5.93e-08
- held-out: 59.1 bits saved, z = 4.08, p = 4.54e-05 (threshold 1.43e-03)

## Failed confirmation (2)

- S12: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 6.15e-01)
- F27: sort_by(bins=8,by=['g3', 'g1'],keep=['g2']) | permute_column(col=g2) (held-out p = 2.15e-01)
