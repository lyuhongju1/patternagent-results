# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The apparent link between g3 and g1 looked strong in the exploration data but did not hold on the held-out part. The cluster result failed in the same way. One reverse-direction test showed a weak hint on held-out data, but it did not reach the confirmation threshold. The data is consistent with no reliable structure beyond what the shuffles preserve. The exploration signals were most likely chance or driven by a few extreme values.

## Confirmed (0)

## Failed confirmation (4)

- S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.97e-01)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 8.62e-01)
- F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g3']) (held-out p = 1.00e+00)
- F28: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.66e-02)
