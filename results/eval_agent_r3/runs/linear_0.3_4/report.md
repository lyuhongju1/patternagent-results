# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The exploration part suggested a link between g1 and g3, and a cluster structure involving g2, g3 and logn. Neither held up on the held-out part, so they may be chance findings or effects too weak to detect with this much data. I found no reliable evidence of row-order structure or of dependence between the other columns. The data is consistent with mostly independent columns, though weak or nonlinear structure cannot be ruled out.

## Confirmed (0)

## Failed confirmation (3)

- S13: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.08e-01)
- S25: cluster(k=4,keep=['g1', 'int', 'cat'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 4.00e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 2.58e-01)
