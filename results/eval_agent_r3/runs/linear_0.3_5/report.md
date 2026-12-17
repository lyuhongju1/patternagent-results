# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The candidate links between g3 and g1, and between g3, cat and int with the other columns, looked strong in the exploration data. None held up on the held-out data. One reverse-direction test showed a weak hint in held-out data, but it did not meet the confirmation bar. The data are consistent with independent columns and no row-order structure. The exploration signals were probably chance or came from features specific to that part of the data.

## Confirmed (0)

## Failed confirmation (4)

- S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.97e-01)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 8.62e-01)
- F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g3']) (held-out p = 1.00e+00)
- F29: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.66e-02)
