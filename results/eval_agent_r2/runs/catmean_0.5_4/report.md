# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one main dependency: g3 varies with the cat level. The cluster results and the g3-g2 grouping result most likely reflect that same link. The data did not show reliable links of logn, int or g1 with the other columns. It did not show row-order structure. One candidate, the plain sort by cat, did not hold up on the held-out part.

## Confirmed (5)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than when g3 is shuffled. So g3 is linked to at least one other column. The link with cat is the clearest candidate.

- origin: survey
- exploration: 202.4 bits saved, p = 9.13e-21
- held-out: 76.3 bits saved, z = 4.84, p = 1.32e-06 (threshold 1.67e-03)

### S8: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

g3 values differ by cat level. Grouping rows by cat makes g3 more compressible than when cat is shuffled. This is the clearest finding.

- origin: survey
- exploration: 166.0 bits saved, p = 3.12e-240
- held-out: 46.1 bits saved, z = 7.34, p = 2.18e-13 (threshold 1.67e-03)

### S23: cluster(k=2,keep=['g3', 'int', 'g2'],on=['cat', 'logn', 'g1']) | permute_columns(cols=['cat', 'logn', 'g1'])

Rows grouped into two clusters by cat, logn and g1 have different g3, int and g2 values. This is most likely the cat-g3 link showing up again, not a separate effect.

- origin: survey
- exploration: 179.9 bits saved, p = 2.18e-43
- held-out: 90.1 bits saved, z = 7.37, p = 1.69e-13 (threshold 1.67e-03)

### S24: cluster(k=2,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2'])

Rows grouped into two clusters by g3, int and g2 have different cat, logn and g1 values. This is the same shared structure seen from the other side, and it is most likely driven by g3 and cat.

- origin: survey
- exploration: 140.2 bits saved, p = 4.13e-20
- held-out: 68.4 bits saved, z = 6.58, p = 4.65e-11 (threshold 1.67e-03)

### F27: sort_by(by=['cat'],keep=['g3', 'g2']) | permute_column(col=cat)

Grouping rows by cat improves compression of g3 and g2 together. Earlier tests found no cat link with g2 alone, so this is most likely carried by g3.

- origin: focused
- exploration: 115.8 bits saved, p = 1.39e-77
- held-out: 24.0 bits saved, z = 3.74, p = 1.82e-04 (threshold 1.67e-03)

## Failed confirmation (1)

- S2: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.88e-03)
