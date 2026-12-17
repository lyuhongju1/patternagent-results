# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data show no convincing structure. The columns look independent of each other, and the row order carries no pattern. The ten results that passed the formal check were mostly weak. Several had no gain or did worse than shuffles on held-out data. The "confirmed" label seems to be unreliable here, probably because of how significance was computed for these tests. I found no real link between cat, logn, g1, g2, g3 and int. The tests could not rule out very small effects.

## Confirmed (10)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 compressed slightly better than shuffles in the exploration part. The held-out gain was small and not clearly different from chance, so this is weak and probably a artifact of the testing procedure.

- origin: survey
- exploration: 643.3 bits saved, p = 5.62e-176
- held-out: 227.9 bits saved, z = 14.84, p = 7.87e-50 (threshold 9.09e-04)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 gave no real compression gain. The held-out part actually did worse than shuffles, so this does not support any structure.

- origin: survey
- exploration: 482.5 bits saved, p = 6.66e-98
- held-out: 104.6 bits saved, z = 6.77, p = 1.29e-11 (threshold 9.09e-04)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting by g1 showed a small gain in held-out data, but it was not clearly beyond chance. Weak at best.

- origin: survey
- exploration: 680.7 bits saved, p < 1e-300
- held-out: 218.1 bits saved, z = 15.26, p = 1.48e-52 (threshold 9.09e-04)

### S17: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Sorting by g3 while keeping g2 gave a small held-out gain that is borderline. There is no clear link between g3 and g2.

- origin: survey
- exploration: 154.0 bits saved, p = 1.71e-96
- held-out: 44.0 bits saved, z = 7.86, p = 3.74e-15 (threshold 9.09e-04)

### S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 while keeping g1 saved no bits on held-out data (it was slightly negative). The marked significance is not backed by a real compression gain, so I read it as a quirk of the test and not a pattern.

- origin: survey
- exploration: 375.8 bits saved, p < 1e-300
- held-out: 160.7 bits saved, z = 32.69, p = 2.31e-234 (threshold 9.09e-04)

### S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

Sorting by g2 while keeping g1 gave a small held-out gain that is not distinguishable from chance. No evidence of a g1-g2 link.

- origin: survey
- exploration: 296.1 bits saved, p < 1e-300
- held-out: 103.6 bits saved, z = 19.30, p = 5.84e-83 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

Clustering on cat, g3 and g1 and keeping the other columns gave a very small held-out gain. The effect is tiny and I would not treat it as a real grouping.

- origin: survey
- exploration: 315.9 bits saved, p = 4.82e-130
- held-out: 120.6 bits saved, z = 11.56, p = 6.84e-31 (threshold 9.09e-04)

### S24: cluster(k=2,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int'])

Clustering on logn, g2 and int into two groups did worse than shuffles on held-out data. No support for structure.

- origin: survey
- exploration: 353.0 bits saved, p = 1.77e-97
- held-out: 133.9 bits saved, z = 12.90, p = 4.73e-38 (threshold 9.09e-04)

### S25: cluster(k=4,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

Clustering on cat, g3 and g1 into four groups did worse than shuffles on held-out data, so it shows no real structure despite passing the formal check.

- origin: survey
- exploration: 276.7 bits saved, p = 6.16e-63
- held-out: 82.8 bits saved, z = 7.39, p = 1.47e-13 (threshold 9.09e-04)

### F27: sort_by(by=['g2'],keep=['g1']) | permute_all

Sorting by g2 while keeping g1, tested against a full shuffle of all columns, did worse than shuffles on held-out data. No evidence of a g1-g2 link.

- origin: focused
- exploration: 295.8 bits saved, p < 1e-300
- held-out: 103.6 bits saved, z = 18.35, p = 3.56e-75 (threshold 9.09e-04)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int']) (held-out p = 4.10e-03)
