# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The candidates were an apparent link between g1 and g3 and a cluster structure over g2, g3 and logn. Neither held on the held-out data, so they may be chance. The survey and focused tests found no reliable row-order structure and no reliable links among the columns. The data may be close to independent columns, or any real effect is too small to detect at this sample size.

## Confirmed (0)

## Failed confirmation (3)

- S13: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.08e-01)
- S25: cluster(k=4,keep=['g1', 'int', 'cat'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 4.00e-01)
- F28: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_column(col=g1) (held-out p = 3.69e-01)
