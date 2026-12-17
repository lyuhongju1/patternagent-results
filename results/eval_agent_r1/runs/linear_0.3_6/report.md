# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. A link between g1 and g3 looked strong in the exploration part and survived changes in direction and binning there. It did not hold on the held-out part, so I can't call it a real pattern. It may be a feature of the exploration sample, or it may be real but too weak to detect in the held-out part. The other columns (int, cat, logn, g2) and the row order showed no evidence of structure.

## Confirmed (0)

## Failed confirmation (5)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.54e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 4.31e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.85e-01)
- F28: sort_by(bins=8,by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 5.23e-01)
