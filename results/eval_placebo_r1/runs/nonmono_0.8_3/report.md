# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows at most weak structure. Two findings were confirmed, both involving g3 sorting, one with a possible slight link to g1. Both are small and should be treated cautiously. The data shows no clear row-order structure and no clear link between cat, int, logn and the other columns. The other survey hints did not hold up.

## Confirmed (2)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting the table by g3 gave a small compression gain over shuffles of g3. This is a weak result. It may reflect g3's value distribution rather than a link to other columns. Treat it with caution.

- origin: survey
- exploration: 162.0 bits saved, p = 3.11e-25
- held-out: 88.7 bits saved, z = 5.61, p = 1.99e-08 (threshold 2.50e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting rows by g3 and keeping only g1 gave a small gain over shuffles of g3, which hints at a slight link between g3 and g1. The effect is weak, and the held-out part showed only a modest gain.

- origin: survey
- exploration: 259.4 bits saved, p < 1e-300
- held-out: 82.6 bits saved, z = 13.36, p = 1.05e-40 (threshold 2.50e-03)

## Failed confirmation (2)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S25: cluster(k=4,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.95e-01)
