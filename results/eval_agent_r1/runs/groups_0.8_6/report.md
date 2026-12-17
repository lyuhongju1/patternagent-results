# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 depend on one another. Every pair is linked, and g3 relates to g1 and g2 together. The confirmed results are all about this block. The other columns (logn, cat, int) showed no confirmed links to the block or to each other. Row order showed no structure. The four-cluster results did not hold up on held-out data, so I draw no conclusion from them. This work does not establish the form of the g1/g2/g3 dependence (for example linear or nonlinear), and it does not show whether the three-way link goes beyond the pairwise links.

## Confirmed (9)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is tied to the other columns, so ordering by it exposes shared structure.

- origin: survey
- exploration: 247.9 bits saved, p = 2.08e-20
- held-out: 63.4 bits saved, z = 3.71, p = 2.11e-04 (threshold 9.09e-04)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than when g2 is shuffled. g2 is tied to the other columns.

- origin: survey
- exploration: 254.1 bits saved, p = 2.28e-26
- held-out: 92.0 bits saved, z = 4.96, p = 7.15e-07 (threshold 9.09e-04)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. g1 is tied to the other columns.

- origin: survey
- exploration: 201.0 bits saved, p = 3.67e-39
- held-out: 127.6 bits saved, z = 3.73, p = 1.88e-04 (threshold 9.09e-04)

### S8: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

g2 values line up with g3. When rows are ordered by g3, g2 is more predictable than under a shuffle.

- origin: survey
- exploration: 98.8 bits saved, p = 1.07e-57
- held-out: 25.8 bits saved, z = 4.34, p = 1.40e-05 (threshold 9.09e-04)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 values line up with g3. When rows are ordered by g3, g1 is more predictable than under a shuffle.

- origin: survey
- exploration: 115.0 bits saved, p = 1.48e-70
- held-out: 25.4 bits saved, z = 5.64, p = 1.70e-08 (threshold 9.09e-04)

### S15: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

g1 values line up with g2. When rows are ordered by g2, g1 is more predictable than under a shuffle.

- origin: survey
- exploration: 90.6 bits saved, p = 1.70e-51
- held-out: 29.3 bits saved, z = 5.59, p = 2.28e-08 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows into two clusters based on g3, logn and g1 makes g2, cat and int compress better than under a shuffle. This most likely comes from the link between g2 and the g1/g3 pair. There is no sign that logn, cat or int contribute.

- origin: survey
- exploration: 150.2 bits saved, p = 6.55e-30
- held-out: 70.6 bits saved, z = 7.16, p = 7.79e-13 (threshold 9.09e-04)

### F27: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

g2 values line up with g1. When rows are ordered by g1, g2 is more predictable than under a shuffle.

- origin: focused
- exploration: 98.6 bits saved, p = 2.50e-52
- held-out: 42.6 bits saved, z = 8.18, p = 2.90e-16 (threshold 9.09e-04)

### F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3)

When rows are ordered by g3, g1 and g2 together are more predictable than under a shuffle. g3 relates to both of them.

- origin: focused
- exploration: 130.5 bits saved, p = 2.56e-66
- held-out: 20.6 bits saved, z = 3.90, p = 9.65e-05 (threshold 9.09e-04)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 1.23e-01)
- S26: cluster(k=4,keep=['g3', 'logn', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 4.50e-03)
