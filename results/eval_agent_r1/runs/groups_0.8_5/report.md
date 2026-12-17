# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data show a dependence among g1, g2 and g3, with g1 linking to both of the others. A two-regime split also appears when rows are clustered on g3, cat and g1. The direct g3 to g2 link did not hold on held-out data. There is no evidence of row-order structure. logn, int and cat show no clear links of their own. The form of the dependence (linear, variance or regime) was not determined.

## Confirmed (6)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than when g3 is shuffled. g3 is linked to at least one other column, and the link holds on held-out data.

- origin: survey
- exploration: 182.7 bits saved, p = 4.27e-17
- held-out: 100.2 bits saved, z = 3.30, p = 9.78e-04 (threshold 1.43e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the whole table compress better than when g1 is shuffled. g1 is linked to other columns, and the link holds on held-out data.

- origin: survey
- exploration: 140.5 bits saved, p = 2.36e-10
- held-out: 99.7 bits saved, z = 3.47, p = 5.20e-04 (threshold 1.43e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g3 and g1 are directly related: ordering rows by g3 leaves g1 smoother than a shuffled g3 would.

- origin: survey
- exploration: 76.6 bits saved, p = 1.72e-33
- held-out: 28.7 bits saved, z = 4.80, p = 1.56e-06 (threshold 1.43e-03)

### S22: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

g1 and g2 are directly related: ordering rows by g1 leaves g2 more orderly than a shuffled g1 would.

- origin: survey
- exploration: 55.3 bits saved, p = 2.45e-17
- held-out: 29.5 bits saved, z = 5.26, p = 1.46e-07 (threshold 1.43e-03)

### S23: cluster(k=2,keep=['logn', 'int', 'g2'],on=['g3', 'cat', 'g1']) | permute_columns(cols=['g3', 'cat', 'g1'])

Grouping rows into two clusters based on g3, cat and g1 also groups the remaining columns (logn, int, g2) in a way that shuffling those three columns does not reproduce. This suggests two regimes, though the data do not say which column carries the split.

- origin: survey
- exploration: 98.3 bits saved, p = 5.93e-08
- held-out: 59.1 bits saved, z = 4.08, p = 4.54e-05 (threshold 1.43e-03)

### F27: sort_by(by=['g1'],keep=['g2', 'g3']) | permute_column(col=g1)

Ordering rows by g1 makes g2 and g3 together more regular than a shuffled g1 does. This is the strongest result, and g1 appears to be the hub of the dependence among the three Gaussian-like columns.

- origin: focused
- exploration: 111.4 bits saved, p = 6.58e-50
- held-out: 53.6 bits saved, z = 10.57, p = 4.01e-26 (threshold 1.43e-03)

## Failed confirmation (1)

- S12: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 6.15e-01)
