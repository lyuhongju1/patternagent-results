# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one clear structure: g1, g2 and g3 depend on each other, and g3 depends on g1 and g2 jointly. The confirmed two-cluster results most likely reflect this block. The four-cluster results did not hold on held-out data. The columns logn, int and cat showed no link to the g block or to each other. Row order showed no structure. I did not work out the exact form of the g relationship, for example whether it is linear or comes from a shared latent factor.

## Confirmed (11)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. g1 is linked to the other columns, mainly g2 and g3.

- origin: survey
- exploration: 872.5 bits saved, p = 1.86e-255
- held-out: 296.3 bits saved, z = 15.79, p = 3.74e-56 (threshold 7.69e-04)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 helps compression compared with a shuffled g2. g2 is tied to the other columns, mainly g1 and g3.

- origin: survey
- exploration: 633.4 bits saved, p = 5.59e-213
- held-out: 237.6 bits saved, z = 13.95, p = 2.95e-44 (threshold 7.69e-04)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 helps compression compared with a shuffled g3. g3 is tied to the other columns, mainly g1 and g2.

- origin: survey
- exploration: 702.8 bits saved, p < 1e-300
- held-out: 185.0 bits saved, z = 12.22, p = 2.50e-34 (threshold 7.69e-04)

### S8: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

With rows sorted by g1, g2 is more regular than it is when g1 is shuffled. g1 and g2 are related.

- origin: survey
- exploration: 267.6 bits saved, p < 1e-300
- held-out: 82.0 bits saved, z = 13.24, p = 5.25e-40 (threshold 7.69e-04)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

With rows sorted by g1, g3 is more regular than it is when g1 is shuffled. g1 and g3 are related, and this is the strongest pairwise link.

- origin: survey
- exploration: 486.3 bits saved, p < 1e-300
- held-out: 152.7 bits saved, z = 30.22, p = 1.11e-200 (threshold 7.69e-04)

### S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

With rows sorted by g2, g3 is more regular than it is when g2 is shuffled. g2 and g3 are related.

- origin: survey
- exploration: 294.7 bits saved, p < 1e-300
- held-out: 97.5 bits saved, z = 18.89, p = 1.28e-79 (threshold 7.69e-04)

### S23: cluster(k=2,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows into two clusters by g1, logn and int gives groups in which g2, cat and g3 are more regular. This is most likely driven by g1's link to g2 and g3, not by logn, int or cat.

- origin: survey
- exploration: 508.1 bits saved, p = 4.79e-202
- held-out: 174.1 bits saved, z = 13.58, p = 5.14e-42 (threshold 7.69e-04)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3'])

Grouping rows into two clusters by g2, cat and g3 gives groups in which g1, logn and int are more regular. This is most likely driven by the link between g1 and the g2/g3 pair.

- origin: survey
- exploration: 400.0 bits saved, p = 2.30e-137
- held-out: 118.6 bits saved, z = 12.40, p = 2.64e-35 (threshold 7.69e-04)

### F27: sort_by(by=['g1'],keep=['g2', 'g3']) | permute_columns(cols=['g2', 'g3'])

With rows sorted by g1, the g2 and g3 pair is more regular than when that pair is shuffled against g1. g1 is linked to g2 and g3 together.

- origin: focused
- exploration: 634.8 bits saved, p < 1e-300
- held-out: 142.6 bits saved, z = 27.51, p = 1.27e-166 (threshold 7.69e-04)

### F28: sort_by(by=['g2'],keep=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

With rows sorted by g2, the g1 and g3 pair is more regular than when that pair is shuffled against g2. g2 is linked to g1 and g3 together.

- origin: focused
- exploration: 487.8 bits saved, p < 1e-300
- held-out: 118.7 bits saved, z = 20.41, p = 1.26e-92 (threshold 7.69e-04)

### F29: sort_by(bins=8,by=['g1', 'g2'],keep=['g3']) | permute_column(col=g3)

With rows sorted by coarse bins of g1 and then g2, g3 is more regular than when g3 is shuffled. g3 depends on g1 and g2 jointly.

- origin: focused
- exploration: 536.0 bits saved, p < 1e-300
- held-out: 172.0 bits saved, z = 32.61, p = 3.01e-233 (threshold 7.69e-04)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int']) (held-out p = 6.15e-02)
- S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3']) (held-out p = 2.16e-03)
