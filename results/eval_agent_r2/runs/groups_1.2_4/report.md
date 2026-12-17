# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three Gaussian-like columns g1, g2 and g3 are linked to each other. The g1-g3 link is the strongest, and it persists within the cat groups. Not found: any pattern in row order, and no confirmed link for logn or int. The cluster results and the joint g1-and-g3 effect on g2 did not hold on held-out data. Whether the g links are linear or nonlinear was not resolved.

## Confirmed (7)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than shuffled copies. g3 is tied to the other columns, mainly the other g columns.

- origin: survey
- exploration: 568.3 bits saved, p = 5.93e-170
- held-out: 149.9 bits saved, z = 4.46, p = 8.30e-06 (threshold 9.09e-04)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 makes the table compress better than when g2 is shuffled. g2 is linked to other columns.

- origin: survey
- exploration: 357.5 bits saved, p = 3.54e-76
- held-out: 64.9 bits saved, z = 3.36, p = 7.85e-04 (threshold 9.09e-04)

### S7: sort_by(by=['g1']) | permute_column(col=g1)

Sorting by g1 makes the table compress better than when g1 is shuffled. g1 is linked to other columns.

- origin: survey
- exploration: 410.6 bits saved, p = 5.04e-66
- held-out: 71.7 bits saved, z = 4.17, p = 3.04e-05 (threshold 9.09e-04)

### S20: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Ordering rows by g3 makes g2 more predictable. g2 and g3 are related.

- origin: survey
- exploration: 213.9 bits saved, p = 2.77e-201
- held-out: 45.3 bits saved, z = 8.87, p = 7.45e-19 (threshold 9.09e-04)

### S21: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 makes g1 more predictable. g1 and g3 are strongly related, the strongest link found.

- origin: survey
- exploration: 306.1 bits saved, p < 1e-300
- held-out: 77.2 bits saved, z = 16.39, p = 2.25e-60 (threshold 9.09e-04)

### S22: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

Ordering rows by g2 makes g1 more predictable. g1 and g2 are related.

- origin: survey
- exploration: 96.5 bits saved, p = 1.96e-54
- held-out: 24.9 bits saved, z = 4.54, p = 5.50e-06 (threshold 9.09e-04)

### F28: sort_by(bins=4,by=['cat', 'g3'],keep=['g1']) | permute_column(col=g1)

Grouping rows by cat and then ordering by g3 makes g1 more predictable. The g1-g3 relation holds within the categories and may differ between them. The test does not separate a category effect from the g3 link alone.

- origin: focused
- exploration: 54.4 bits saved, p = 3.33e-20
- held-out: 57.2 bits saved, z = 3.58, p = 3.39e-04 (threshold 9.09e-04)

## Failed confirmation (4)

- S24: cluster(k=2,keep=['cat', 'int', 'g2'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 1.85e-01)
- S25: cluster(k=4,keep=['logn', 'g3', 'g1'],on=['cat', 'int', 'g2']) | permute_columns(cols=['cat', 'int', 'g2']) (held-out p = 2.77e-01)
- S26: cluster(k=4,keep=['cat', 'int', 'g2'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 1.07e-01)
- F27: sort_by(bins=4,by=['g1', 'g3'],keep=['g2']) | permute_column(col=g2) (held-out p = 3.69e-01)
