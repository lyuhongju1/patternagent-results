# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data is mostly independent columns. The only hints are weak links between category and g3, and between the group of logn, g2 and g3 and the group of g1, category and the integer column. All the effects are small and several were not strong in the held-out part. One finding, the g3 sort, reversed direction in the held-out part. No strong structure was found. Row order carries no pattern.

## Confirmed (5)

### S4: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by category compresses slightly better than the same sort with the category column shuffled. This is a weak sign that category is tied to the other columns. The held-out gain was small.

- origin: survey
- exploration: 262.1 bits saved, p = 3.22e-24
- held-out: 145.8 bits saved, z = 8.91, p = 5.25e-19 (threshold 1.43e-03)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 gave a gain in exploration. In the held-out part the gain went the other way, so this is weak and probably not a stable pattern.

- origin: survey
- exploration: 228.5 bits saved, p = 2.27e-21
- held-out: 89.1 bits saved, z = 4.64, p = 3.50e-06 (threshold 1.43e-03)

### S19: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Sorting by category and looking at g3 gave a small gain over shuffling category. This hints that g3 values differ somewhat between categories. The effect was small in the held-out part.

- origin: survey
- exploration: 159.3 bits saved, p = 7.86e-130
- held-out: 79.2 bits saved, z = 13.27, p = 3.48e-40 (threshold 1.43e-03)

### S24: cluster(k=2,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3'])

Grouping rows by similarity in logn, g2 and g3 gave groups that compress g1, category and the integer column a little better than shuffled data. This suggests a weak link between those two sets of columns. The effect is modest.

- origin: survey
- exploration: 141.1 bits saved, p = 3.17e-35
- held-out: 50.7 bits saved, z = 4.96, p = 7.05e-07 (threshold 1.43e-03)

### F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3)

Sorting by category and looking at g3, with g3 shuffled as the null, gave a small gain. This is consistent with g3 differing a little by category. The effect is small.

- origin: focused
- exploration: 160.9 bits saved, p = 1.69e-197
- held-out: 77.5 bits saved, z = 12.87, p = 6.46e-38 (threshold 1.43e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['logn', 'g2', 'g3'],on=['g1', 'cat', 'int']) | permute_columns(cols=['g1', 'cat', 'int']) (held-out p = 5.54e-01)
- S26: cluster(k=4,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3']) (held-out p = 2.85e-01)
