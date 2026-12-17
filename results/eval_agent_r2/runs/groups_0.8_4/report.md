# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed relationship, between g2 and g3. It held on the held-out part and with either column shuffled. The clustering result probably reflects the same link. The g1-g3 link did not hold on held-out data. The cluster results involving cat and int were not confirmed either. Nothing was found for logn, cat or int, and there was no row-order structure. Absence of evidence is not proof that those columns are unrelated.

## Confirmed (5)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than when g2 is shuffled. g2 is linked to the other columns, mainly g3. Part of this may come from g2's own heavy-tailed shape.

- origin: survey
- exploration: 167.7 bits saved, p = 1.44e-10
- held-out: 87.0 bits saved, z = 4.59, p = 4.42e-06 (threshold 1.11e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is linked to the other columns, mainly g2.

- origin: survey
- exploration: 182.2 bits saved, p = 2.71e-12
- held-out: 114.7 bits saved, z = 6.97, p = 3.08e-12 (threshold 1.11e-03)

### S13: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

With rows ordered by g2, g3 compresses better than it does when g2 is shuffled. g3's values depend on g2.

- origin: survey
- exploration: 86.1 bits saved, p = 1.30e-39
- held-out: 22.4 bits saved, z = 4.31, p = 1.63e-05 (threshold 1.11e-03)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1'])

Rows were grouped into two clusters using logn, g3 and g1. Those groups line up with g2, cat and int better than shuffled values do. This is most likely the g2-g3 link again, and it does not show that logn, g1, cat or int are involved.

- origin: survey
- exploration: 104.0 bits saved, p = 2.40e-15
- held-out: 59.6 bits saved, z = 7.46, p = 8.81e-14 (threshold 1.11e-03)

### F27: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g3)

This is the same g2-g3 link, checked by shuffling g3 instead of g2. With rows ordered by g2, the real g3 compresses better than shuffled g3, so the link goes both ways.

- origin: focused
- exploration: 87.4 bits saved, p = 8.95e-36
- held-out: 23.1 bits saved, z = 4.49, p = 7.05e-06 (threshold 1.11e-03)

## Failed confirmation (4)

- S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S24: cluster(k=2,keep=['logn', 'g3', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 9.23e-02)
- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 3.70e-03)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 2.63e-01)
