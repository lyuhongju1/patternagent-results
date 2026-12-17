# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a real dependence among the three Gaussian-like columns g1, g2 and g3. Each pair is linked, and g1 is linked to g2 and g3 together. The cluster findings are most likely the same dependence seen another way. A test that clustered the three columns and looked at the other columns found no link, and cat, int and logn showed nothing on their own. Row order carries no structure. The tests do not say what form the dependence takes, such as linear or nonlinear, or whether g2 and g3 are linked directly or only through g1.

## Confirmed (11)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 makes the whole table more compressible than when g1 is shuffled, so g1 is linked to the other columns.

- origin: survey
- exploration: 735.4 bits saved, p = 9.12e-221
- held-out: 327.0 bits saved, z = 17.58, p = 3.67e-69 (threshold 9.09e-04)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 makes the table more compressible than when g2 is shuffled, so g2 is linked to the other columns.

- origin: survey
- exploration: 623.2 bits saved, p = 2.46e-160
- held-out: 191.0 bits saved, z = 10.38, p = 2.97e-25 (threshold 9.09e-04)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table more compressible than when g3 is shuffled, so g3 is linked to the other columns.

- origin: survey
- exploration: 508.0 bits saved, p = 2.59e-107
- held-out: 131.4 bits saved, z = 7.81, p = 5.89e-15 (threshold 9.09e-04)

### S10: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

When rows are sorted by g1, g2 becomes smoother and compresses better, so g1 and g2 are directly related.

- origin: survey
- exploration: 310.6 bits saved, p < 1e-300
- held-out: 115.7 bits saved, z = 19.39, p = 8.89e-84 (threshold 9.09e-04)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are sorted by g1, g3 becomes smoother and compresses better, so g1 and g3 are directly related.

- origin: survey
- exploration: 220.4 bits saved, p = 5.58e-238
- held-out: 110.8 bits saved, z = 22.14, p = 1.40e-108 (threshold 9.09e-04)

### S21: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

When rows are sorted by g2, g3 becomes smoother and compresses better, so g2 and g3 are directly related.

- origin: survey
- exploration: 200.3 bits saved, p = 2.45e-203
- held-out: 56.4 bits saved, z = 10.23, p = 1.42e-24 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows by similarity in g1, logn and int gives groups in which cat, g2 and g3 compress better. This is most likely the g1 link to g2 and g3 showing up through the clustering.

- origin: survey
- exploration: 406.0 bits saved, p = 3.53e-191
- held-out: 185.2 bits saved, z = 19.41, p = 6.61e-84 (threshold 9.09e-04)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows by similarity in cat, g2 and g3 gives groups in which g1, logn and int compress better. This is most likely driven by the g1 link to g2 and g3.

- origin: survey
- exploration: 323.3 bits saved, p = 2.85e-112
- held-out: 129.4 bits saved, z = 11.73, p = 8.52e-32 (threshold 9.09e-04)

### S25: cluster(k=4,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

With four groups formed from g1, logn and int, cat, g2 and g3 compress better. The effect is weaker than with two groups and probably reflects the g1 link to g2 and g3.

- origin: survey
- exploration: 239.0 bits saved, p = 1.53e-55
- held-out: 54.4 bits saved, z = 3.87, p = 1.08e-04 (threshold 9.09e-04)

### S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

With four groups formed from cat, g2 and g3, g1, logn and int compress better. This probably reflects the g1 link to g2 and g3.

- origin: survey
- exploration: 402.1 bits saved, p = 8.56e-128
- held-out: 116.8 bits saved, z = 10.13, p = 4.05e-24 (threshold 9.09e-04)

### F27: sort_by(by=['g1'],keep=['g2', 'g3']) | permute_column(col=g1)

Sorting by g1 makes g2 and g3 together more compressible, which confirms a joint dependence of g1, g2 and g3.

- origin: focused
- exploration: 519.4 bits saved, p < 1e-300
- held-out: 192.9 bits saved, z = 30.99, p = 7.65e-211 (threshold 9.09e-04)

## Failed confirmation (0)

(none)
