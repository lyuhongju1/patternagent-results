# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data look like largely independent columns with no row-order structure. The four confirmed results are weak and inconsistent. Several saved no bits, or went the wrong way, on held-out data. The most that can be said is a faint and tentative link between g3 and category. No strong relationships were found between int, g1, g2, g3, logn and cat. I would not treat any of these findings as robust.

## Confirmed (4)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 gave a small compression gain over shuffled g3. The held-out gain was weak and unconvincing, so this is probably just g3's own value distribution and not a real link with other columns.

- origin: survey
- exploration: 184.0 bits saved, p = 8.45e-20
- held-out: 113.8 bits saved, z = 6.81, p = 9.57e-12 (threshold 2.00e-03)

### S7: sort_by(by=['cat']) | permute_column(col=cat)

Sorting by the category column gave a slight gain in exploration. On the held-out part it did not hold up and the saving went the wrong way. Treat this as no real pattern, even though it is marked confirmed.

- origin: survey
- exploration: 67.6 bits saved, p = 2.18e-08
- held-out: 59.0 bits saved, z = 4.87, p = 1.09e-06 (threshold 2.00e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

Sorting by g3 and looking at the category column suggested a weak link between g3 and category. The held-out gain was small and not clearly distinguishable from chance, so the link is tentative at best.

- origin: survey
- exploration: 139.7 bits saved, p = 1.23e-181
- held-out: 58.5 bits saved, z = 15.38, p = 2.11e-53 (threshold 2.00e-03)

### F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3)

Sorting by category and looking at g3 showed no useful compression gain on the held-out part, where the saving was slightly negative. Despite the confirmed label, there is no practical evidence that g3 differs by category.

- origin: focused
- exploration: 101.4 bits saved, p = 2.19e-56
- held-out: 28.7 bits saved, z = 5.07, p = 4.03e-07 (threshold 2.00e-03)

## Failed confirmation (1)

- S25: cluster(k=4,keep=['g2', 'g1', 'cat'],on=['int', 'g3', 'logn']) | permute_columns(cols=['int', 'g3', 'logn']) (held-out p = 4.76e-03)
