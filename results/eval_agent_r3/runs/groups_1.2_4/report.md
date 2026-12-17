# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous g columns (g1, g2, g3) depend on one another, and the link is confirmed on held-out data. g3 is the most informative about the other two. The categorical column, the integer column, the skewed positive column and row order showed no confirmed structure. The cluster-based results that involved those columns did not hold on held-out data. These tests show dependence but not its form or cause. The form could be nonlinear, or the columns could share a hidden factor.

## Confirmed (8)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than shuffling g3 does. g3 is tied to the other columns, mainly g1 and g2.

- origin: survey
- exploration: 568.3 bits saved, p = 5.93e-170
- held-out: 149.9 bits saved, z = 4.46, p = 8.30e-06 (threshold 9.09e-04)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 makes the table compress better than shuffling g2 does. g2 is linked to other columns.

- origin: survey
- exploration: 357.5 bits saved, p = 3.54e-76
- held-out: 64.9 bits saved, z = 3.36, p = 7.85e-04 (threshold 9.09e-04)

### S7: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 makes the table compress better than shuffling g1 does. g1 is linked to other columns.

- origin: survey
- exploration: 410.6 bits saved, p = 5.04e-66
- held-out: 71.7 bits saved, z = 4.17, p = 3.04e-05 (threshold 9.09e-04)

### S20: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Sorting by g3 makes g2 more regular. g2 depends on g3.

- origin: survey
- exploration: 213.9 bits saved, p = 2.77e-201
- held-out: 45.3 bits saved, z = 8.87, p = 7.45e-19 (threshold 9.09e-04)

### S21: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 makes g1 more regular. This is the strongest link found, and it held up on the held-out part.

- origin: survey
- exploration: 306.1 bits saved, p < 1e-300
- held-out: 77.2 bits saved, z = 16.39, p = 2.25e-60 (threshold 9.09e-04)

### S22: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

Sorting by g2 makes g1 more regular, so g1 and g2 are linked.

- origin: survey
- exploration: 96.5 bits saved, p = 1.96e-54
- held-out: 24.9 bits saved, z = 4.54, p = 5.50e-06 (threshold 9.09e-04)

### F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Sorting by g3 makes g1 and g2 more regular together. The three g columns share structure.

- origin: focused
- exploration: 409.1 bits saved, p < 1e-300
- held-out: 36.5 bits saved, z = 7.78, p = 7.48e-15 (threshold 9.09e-04)

### F28: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

Sorting by g1 makes g2 more regular. This is a direct link between g1 and g2.

- origin: focused
- exploration: 113.9 bits saved, p = 2.76e-64
- held-out: 29.6 bits saved, z = 6.57, p = 5.05e-11 (threshold 9.09e-04)

## Failed confirmation (3)

- S24: cluster(k=2,keep=['cat', 'int', 'g2'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 1.85e-01)
- S25: cluster(k=4,keep=['logn', 'g3', 'g1'],on=['cat', 'int', 'g2']) | permute_columns(cols=['cat', 'int', 'g2']) (held-out p = 2.77e-01)
- S26: cluster(k=4,keep=['cat', 'int', 'g2'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 1.07e-01)
