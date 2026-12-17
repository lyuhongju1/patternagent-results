# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The apparent link between g2 and g3 was strong in the exploration part. It did not hold in the held-out part, so it is most likely a chance result or too weak to detect reliably. The other survey results were not significant after correction. We found no reliable evidence of links between columns or of structure in row order.

## Confirmed (0)

## Failed confirmation (3)

- S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.00e+00)
- F27: sort_by(by=['g3'],keep=['g2']) | permute_columns(cols=['g2']) (held-out p = 1.00e+00)
- F28: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2) (held-out p = 2.77e-01)
