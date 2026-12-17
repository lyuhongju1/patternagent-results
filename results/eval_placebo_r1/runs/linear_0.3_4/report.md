# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. Two candidates reached confirmation, and neither held up on the held-out part of the data. The targeted follow-up tests found no dependence between the columns either. The data is consistent with independent noise columns and no row-order structure. This does not rule out weak effects that the sample was too small to detect.

## Confirmed (0)

## Failed confirmation (2)

- S13: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.08e-01)
- S25: cluster(k=4,keep=['g1', 'int', 'cat'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 4.00e-01)
