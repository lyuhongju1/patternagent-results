# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Summary: No finding was confirmed. The two candidates that passed the exploration threshold did not hold on the held-out part. The data shows no reliable row-order structure and no reliable link between columns, including category effects on the spread of the wide-ranging column. These tests cannot rule out weak effects. Within what was tested, the data looks like independent columns.

## Confirmed (0)

## Failed confirmation (2)

- S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.97e-01)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 8.62e-01)
