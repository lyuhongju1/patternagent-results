# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The apparent link between g2 and g3 in the exploration data did not hold on the held-out part, so it is probably chance or too weak to detect. The data shows no reliable row-order structure or column dependence. I can't rule out a small effect.

## Confirmed (0)

## Failed confirmation (3)

- S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.00e+00)
- F27: sort_by(by=['g3'],keep=['g2']) | permute_columns(cols=['g2']) (held-out p = 1.00e+00)
- F28: sort_by(by=['g2'],keep=['g3']) | permute_columns(cols=['g3']) (held-out p = 3.69e-01)
