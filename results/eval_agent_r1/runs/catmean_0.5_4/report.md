# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one main structure: the g3 column depends on the category. Several tests confirmed this from different directions. g2 adds little beyond it. g1, logn and int showed no confirmed links, and no confirmed row-order structure. Sorting by category alone did not confirm on the held-out part. The cluster results probably reflect the category and g3 link and not separate effects. This is a statistical association, not a causal one.

## Confirmed (5)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than the same sort on a shuffled g3. So g3 is tied to the other columns, and the link is most likely to the category column.

- origin: survey
- exploration: 202.4 bits saved, p = 9.13e-21
- held-out: 76.3 bits saved, z = 4.84, p = 1.32e-06 (threshold 1.67e-03)

### S8: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Grouping rows by category makes g3 compress better than when the category labels are shuffled. g3 values differ systematically between categories.

- origin: survey
- exploration: 166.0 bits saved, p = 3.12e-240
- held-out: 46.1 bits saved, z = 7.34, p = 2.18e-13 (threshold 1.67e-03)

### S23: cluster(k=2,keep=['g3', 'int', 'g2'],on=['cat', 'logn', 'g1']) | permute_columns(cols=['cat', 'logn', 'g1'])

Clustering rows on category, logn and g1 groups together rows with similar g3, int and g2 values. This holds more than for shuffled rows. It is probably driven by the category and g3 link, since g1 and logn showed no link on their own.

- origin: survey
- exploration: 179.9 bits saved, p = 2.18e-43
- held-out: 90.1 bits saved, z = 7.37, p = 1.69e-13 (threshold 1.67e-03)

### S24: cluster(k=2,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2'])

Clustering rows on g3, int and g2 groups together rows with similar category, logn and g1. This is the same cross-link seen from the other side, and it probably reflects the category and g3 link.

- origin: survey
- exploration: 140.2 bits saved, p = 4.13e-20
- held-out: 68.4 bits saved, z = 6.58, p = 4.65e-11 (threshold 1.67e-03)

### F28: sort_by(by=['cat'],keep=['g3', 'g2']) | permute_column(col=cat)

Grouping rows by category makes g3 and g2 together compress better than when the category labels are shuffled. The effect is weaker than for g3 alone, so g2 adds little beyond g3.

- origin: focused
- exploration: 115.8 bits saved, p = 1.39e-77
- held-out: 24.0 bits saved, z = 3.74, p = 1.82e-04 (threshold 1.67e-03)

## Failed confirmation (1)

- S2: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.88e-03)
