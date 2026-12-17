# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data show one confirmed relationship: g1 and g3 are linked, and it holds in both directions and on held-out data. The data show no confirmed link for g2, cat, int or logn. There is no structure in row order. The g1-only sort and the cluster result did not hold on held-out data. They are not findings. The tests do not show the exact shape of the g1-g3 link.

## Confirmed (4)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. This means g3 is related to the other columns. The follow-up tests point to g1 as the partner.

- origin: survey
- exploration: 162.0 bits saved, p = 3.11e-25
- held-out: 88.7 bits saved, z = 5.61, p = 1.99e-08 (threshold 1.67e-03)

### S12: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, g1 follows a smooth pattern. Shuffling g3 destroys that pattern. So g1 and g3 are linked.

- origin: survey
- exploration: 259.4 bits saved, p < 1e-300
- held-out: 82.6 bits saved, z = 13.36, p = 1.05e-40 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

The same g1-g3 link appears when g1 is the column that gets shuffled. Ordered by g3, the real g1 values compress much better than shuffled ones. The link does not depend on which column is shuffled.

- origin: focused
- exploration: 258.9 bits saved, p < 1e-300
- held-out: 82.0 bits saved, z = 15.25, p = 1.60e-52 (threshold 1.67e-03)

### F28: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

The link also shows in the reverse direction. Ordered by g1, g3 is more predictable than shuffled g3. The effect is weaker in this direction than when ordering by g3.

- origin: focused
- exploration: 176.0 bits saved, p = 2.30e-224
- held-out: 29.6 bits saved, z = 5.89, p = 3.83e-09 (threshold 1.67e-03)

## Failed confirmation (2)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S25: cluster(k=4,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.95e-01)
