# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows at most weak links between g3 and the other columns, and between the group of g3, int and logn and the group of g2, cat and g1. The retests I ran on other leads did not hold up, and I found no row-order structure. The confirmed effects are small, and their held-out p-values are not strong. The columns are mostly independent. I cannot name a specific mechanism.

## Confirmed (3)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 made the table compress slightly better than when g3 was shuffled. This suggests a possible link between g3 and the other columns. The effect is weak and I would treat it cautiously.

- origin: survey
- exploration: 284.6 bits saved, p = 3.69e-37
- held-out: 89.5 bits saved, z = 4.93, p = 8.15e-07 (threshold 2.50e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and looking only at g1 gave a small compression gain over the shuffle. This hints at a weak relation between g3 and g1. The held-out evidence is marginal.

- origin: survey
- exploration: 228.7 bits saved, p = 2.10e-276
- held-out: 82.4 bits saved, z = 15.98, p = 1.78e-57 (threshold 2.50e-03)

### S25: cluster(k=4,keep=['g2', 'cat', 'g1'],on=['g3', 'int', 'logn']) | permute_columns(cols=['g3', 'int', 'logn'])

Grouping rows by clusters of g3, int and logn, then compressing g2, cat and g1, gave a small gain over the shuffle. This hints that those two sets of columns are weakly related. The effect is modest and is not clearly attributable to any one column.

- origin: survey
- exploration: 84.4 bits saved, p = 6.75e-05
- held-out: 48.8 bits saved, z = 3.79, p = 1.50e-04 (threshold 2.50e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.34e-02)
