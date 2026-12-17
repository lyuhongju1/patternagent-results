# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The only real structure found is a strong relationship among the three continuous columns g1, g2 and g3, and it held on the held-out data. The confirmed cluster-based results most likely reflect this same relationship. The data showed no sign that cat, logn or int are linked to anything. It also showed no row-order structure. A weak hint that the g relationship varies by cat did not pass the significance bar. One finer cluster result was not confirmed.

## Confirmed (11)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than shuffled copies, so g3 is linked to other columns, mainly the other g columns.

- origin: survey
- exploration: 643.3 bits saved, p = 5.62e-176
- held-out: 227.9 bits saved, z = 14.84, p = 7.87e-50 (threshold 8.33e-04)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than shuffled copies, so g2 is linked to other columns.

- origin: survey
- exploration: 482.5 bits saved, p = 6.66e-98
- held-out: 104.6 bits saved, z = 6.77, p = 1.29e-11 (threshold 8.33e-04)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than shuffled copies, so g1 is linked to other columns.

- origin: survey
- exploration: 680.7 bits saved, p < 1e-300
- held-out: 218.1 bits saved, z = 15.26, p = 1.48e-52 (threshold 8.33e-04)

### S17: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

With rows sorted by g3, g2 compresses better than when g3 is shuffled, so g2 and g3 are related.

- origin: survey
- exploration: 154.0 bits saved, p = 1.71e-96
- held-out: 44.0 bits saved, z = 7.86, p = 3.74e-15 (threshold 8.33e-04)

### S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows sorted by g3, g1 compresses much better than when g3 is shuffled, so g1 and g3 are strongly related.

- origin: survey
- exploration: 375.8 bits saved, p < 1e-300
- held-out: 160.7 bits saved, z = 32.69, p = 2.31e-234 (threshold 8.33e-04)

### S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

With rows sorted by g2, g1 compresses better than when g2 is shuffled, so g1 and g2 are related.

- origin: survey
- exploration: 296.1 bits saved, p < 1e-300
- held-out: 103.6 bits saved, z = 19.30, p = 5.84e-83 (threshold 8.33e-04)

### S23: cluster(k=2,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

Grouping rows by similarity in cat, g3 and g1 gives groups that also organize logn, g2 and int. This is most likely carried by the g1, g3 and g2 relationship, since cat, logn and int showed no links of their own.

- origin: survey
- exploration: 315.9 bits saved, p = 4.82e-130
- held-out: 120.6 bits saved, z = 11.56, p = 6.84e-31 (threshold 8.33e-04)

### S24: cluster(k=2,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int'])

Grouping rows by similarity in logn, g2 and int gives groups that organize cat, g3 and g1. This is most likely driven by g2's link to g1 and g3.

- origin: survey
- exploration: 353.0 bits saved, p = 1.77e-97
- held-out: 133.9 bits saved, z = 12.90, p = 4.73e-38 (threshold 8.33e-04)

### S25: cluster(k=4,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

A finer grouping of rows by cat, g3 and g1 still organizes logn, g2 and int better than shuffled data. This is most likely the same g-column relationship.

- origin: survey
- exploration: 276.7 bits saved, p = 6.16e-63
- held-out: 82.8 bits saved, z = 7.39, p = 1.47e-13 (threshold 8.33e-04)

### F27: sort_by(bins=8,by=['g3', 'g1'],keep=['g2']) | permute_columns(cols=['g3', 'g1'])

Sorting by g3 and then g1 makes g2 compress better than when g3 and g1 are shuffled together, so g2 depends on g1 and g3 jointly.

- origin: focused
- exploration: 108.6 bits saved, p = 2.16e-102
- held-out: 38.5 bits saved, z = 7.03, p = 2.04e-12 (threshold 8.33e-04)

### F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

With rows sorted by g3, g1 and g2 together compress much better than when they are shuffled as a pair, a strong three-way link among the g columns.

- origin: focused
- exploration: 442.6 bits saved, p < 1e-300
- held-out: 143.5 bits saved, z = 23.72, p = 2.33e-124 (threshold 8.33e-04)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int']) (held-out p = 4.10e-03)
