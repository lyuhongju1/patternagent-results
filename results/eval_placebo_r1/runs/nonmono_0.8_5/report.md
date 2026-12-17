# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows at most very faint structure: a possible weak link between g1 and g3, and a weak cluster-level link between the column sets (cat, g2, g3) and (logn, int, g1). There is no evidence of row-order structure. Most columns look independent. The confirmed findings are marginal and should be treated with caution.

## Confirmed (3)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 gave a small compression gain over shuffles. This is a weak, marginal pattern in g3's own distribution. It should be treated cautiously.

- origin: survey
- exploration: 278.0 bits saved, p = 2.48e-33
- held-out: 66.2 bits saved, z = 4.12, p = 3.73e-05 (threshold 2.50e-03)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting rows by g1 and looking at g3 gave a slight gain over shuffling g1. This hints at a faint link between g1 and g3, but the evidence is weak.

- origin: survey
- exploration: 170.3 bits saved, p = 1.28e-119
- held-out: 31.4 bits saved, z = 6.20, p = 5.47e-10 (threshold 2.50e-03)

### S26: cluster(k=4,keep=['logn', 'int', 'g1'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows into clusters by cat, g2 and g3 made logn, int and g1 compress slightly better than when those three columns were shuffled. This suggests a faint grouping structure shared across the two column sets. It is weak.

- origin: survey
- exploration: 92.7 bits saved, p = 1.01e-07
- held-out: 52.6 bits saved, z = 4.27, p = 1.96e-05 (threshold 2.50e-03)

## Failed confirmation (1)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.08e-02)
