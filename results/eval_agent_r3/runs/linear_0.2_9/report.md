# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested a link between g1 and g3, but it did not hold on the held-out part. It may be chance or too weak to detect with this amount of data. The data show no reliable structure in the other columns or in the row order.

## Confirmed (0)

## Failed confirmation (3)

- S18: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.15e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.69e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.86e-01)
