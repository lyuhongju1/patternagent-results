# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data show no reliable structure. The ten confirmed results are weak and inconsistent. Several saved nothing or did worse than the shuffles on held-out data, and the few small gains were borderline. The columns look like independent draws: Gaussian g1-g3, skewed logn, categorical cat and small-integer int. I found no convincing row-order structure and no convincing links between columns. I can't rule out a very weak effect, but nothing here supports one.

## Confirmed (10)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 and shuffling g1 gave only a weak, unreliable gain. The held-out saving is small and not distinguishable from chance, so this is not convincing evidence of structure.

- origin: survey
- exploration: 735.4 bits saved, p = 9.12e-221
- held-out: 327.0 bits saved, z = 17.58, p = 3.67e-69 (threshold 1.00e-03)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 gave no gain on held-out data. The held-out result is worse than the shuffles, so this does not support any pattern.

- origin: survey
- exploration: 623.2 bits saved, p = 2.46e-160
- held-out: 191.0 bits saved, z = 10.38, p = 2.97e-25 (threshold 1.00e-03)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 showed a small gain that stayed positive on held-out data but is weak and not clearly beyond chance. It is a tentative hint at best.

- origin: survey
- exploration: 508.0 bits saved, p = 2.59e-107
- held-out: 131.4 bits saved, z = 7.81, p = 5.89e-15 (threshold 1.00e-03)

### S10: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

Sorting by g1 while keeping g2 gave a small held-out gain that is borderline. It is weak evidence of a g1-g2 link and would need replication.

- origin: survey
- exploration: 310.6 bits saved, p < 1e-300
- held-out: 115.7 bits saved, z = 19.39, p = 8.89e-84 (threshold 1.00e-03)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting by g1 while keeping g3 did not save bits on held-out data. The held-out result was slightly worse than the shuffles, so the earlier gain did not replicate.

- origin: survey
- exploration: 220.4 bits saved, p = 5.58e-238
- held-out: 110.8 bits saved, z = 22.14, p = 1.40e-108 (threshold 1.00e-03)

### S21: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

Sorting by g2 while keeping g3 gave a small held-out gain that is not distinguishable from chance. It is not evidence of a g2-g3 link.

- origin: survey
- exploration: 200.3 bits saved, p = 2.45e-203
- held-out: 56.4 bits saved, z = 10.23, p = 1.42e-24 (threshold 1.00e-03)

### S23: cluster(k=2,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows into two clusters by g1, logn and int and shuffling those three together gave a small held-out gain. It is modest and does not clearly show those columns are linked to cat, g2 and g3.

- origin: survey
- exploration: 406.0 bits saved, p = 3.53e-191
- held-out: 185.2 bits saved, z = 19.41, p = 6.61e-84 (threshold 1.00e-03)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Two clusters built from cat, g2 and g3 did not help on held-out data. The result was worse than the shuffles, so there is no support for a pattern.

- origin: survey
- exploration: 323.3 bits saved, p = 2.85e-112
- held-out: 129.4 bits saved, z = 11.73, p = 8.52e-32 (threshold 1.00e-03)

### S25: cluster(k=4,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Four clusters built from g1, logn and int did worse than the shuffles on held-out data. This is not a pattern.

- origin: survey
- exploration: 239.0 bits saved, p = 1.53e-55
- held-out: 54.4 bits saved, z = 3.87, p = 1.08e-04 (threshold 1.00e-03)

### S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Four clusters built from cat, g2 and g3 gave a held-out gain that was borderline. It conflicts with the two-cluster version of the same test, so it is weak and inconsistent evidence.

- origin: survey
- exploration: 402.1 bits saved, p = 8.56e-128
- held-out: 116.8 bits saved, z = 10.13, p = 4.05e-24 (threshold 1.00e-03)

## Failed confirmation (0)

(none)
