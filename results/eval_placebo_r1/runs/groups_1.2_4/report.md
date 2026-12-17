# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows little reliable structure. Row order carries nothing, and the cluster-based candidates failed on held-out data. The seven confirmed results mostly look like quirks of the sort-then-compress test, which shows up as tiny p-values alongside negative or negligible gains. The only consistent hint is a weak link between g2 and g3, supported by two tests with modest evidence. The data does not show clear links involving cat, int or logn, and I would not claim any strong pattern.

## Confirmed (7)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 was flagged as compressing differently from a shuffle of g3. This is probably a quirk of the test. The held-out gain was not distinguishable from chance, so I would not treat it as real structure.

- origin: survey
- exploration: 568.3 bits saved, p = 5.93e-170
- held-out: 149.9 bits saved, z = 4.46, p = 8.30e-06 (threshold 1.00e-03)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 was flagged, but on held-out data it compressed worse than the shuffles. This is most likely an artifact of the test and not a pattern.

- origin: survey
- exploration: 357.5 bits saved, p = 3.54e-76
- held-out: 64.9 bits saved, z = 3.36, p = 7.85e-04 (threshold 1.00e-03)

### S7: sort_by(by=['g1']) | permute_column(col=g1)

Sorting by g1 gave a small gain over shuffles. On held-out data this was weak and not clearly different from chance. It is likely noise.

- origin: survey
- exploration: 410.6 bits saved, p = 5.04e-66
- held-out: 71.7 bits saved, z = 4.17, p = 3.04e-05 (threshold 1.00e-03)

### S20: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

With rows sorted by g3, g2 looked slightly more compressible than a shuffle would be. This hints at a weak link between g3 and g2. The evidence is marginal, and the same link did not stand out in the other tests.

- origin: survey
- exploration: 213.9 bits saved, p = 2.77e-201
- held-out: 45.3 bits saved, z = 8.87, p = 7.45e-19 (threshold 1.00e-03)

### S21: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 with g1 kept was flagged, but the held-out data showed no actual compression gain. The small p-value comes from the compressor's behaviour and does not show a real g3–g1 link.

- origin: survey
- exploration: 306.1 bits saved, p < 1e-300
- held-out: 77.2 bits saved, z = 16.39, p = 2.25e-60 (threshold 1.00e-03)

### S22: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

Sorting by g2 with g1 kept gave a small gain over shuffles. The held-out result was not distinguishable from chance, so this is weak at best.

- origin: survey
- exploration: 96.5 bits saved, p = 1.96e-54
- held-out: 24.9 bits saved, z = 4.54, p = 5.50e-06 (threshold 1.00e-03)

### F27: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2)

With rows sorted by g3, shuffling g2 made it compress worse. This is again a hint of a modest link between g3 and g2. It is the most consistent signal in the run, but the effect is small.

- origin: focused
- exploration: 213.1 bits saved, p = 5.19e-285
- held-out: 45.8 bits saved, z = 8.17, p = 2.97e-16 (threshold 1.00e-03)

## Failed confirmation (3)

- S24: cluster(k=2,keep=['cat', 'int', 'g2'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 1.85e-01)
- S25: cluster(k=4,keep=['logn', 'g3', 'g1'],on=['cat', 'int', 'g2']) | permute_columns(cols=['cat', 'int', 'g2']) (held-out p = 2.77e-01)
- S26: cluster(k=4,keep=['cat', 'int', 'g2'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 1.07e-01)
