# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a link between g1 and g3 that held on the held-out part. The cluster result probably reflects the same link. g2, logn, int, cat and row order showed no structure in the tests run. The plain sort by g1 alone did not confirm.

## Confirmed (3)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table compress better than when g3 is shuffled. g3 is tied to the other columns, mainly g1.

- origin: survey
- exploration: 278.0 bits saved, p = 2.48e-33
- held-out: 66.2 bits saved, z = 4.12, p = 3.73e-05 (threshold 2.50e-03)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting by g1 makes g3 more regular than when g1 is shuffled. g1 and g3 are linked, and the link may be nonlinear.

- origin: survey
- exploration: 170.3 bits saved, p = 1.28e-119
- held-out: 31.4 bits saved, z = 6.20, p = 5.47e-10 (threshold 2.50e-03)

### S26: cluster(k=4,keep=['logn', 'int', 'g1'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows by cat, g2 and g3 puts rows with similar logn, int and g1 together. This is most likely the g1–g3 link seen through g3, not a separate structure.

- origin: survey
- exploration: 92.7 bits saved, p = 1.01e-07
- held-out: 52.6 bits saved, z = 4.27, p = 1.96e-05 (threshold 2.50e-03)

## Failed confirmation (1)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.08e-02)
