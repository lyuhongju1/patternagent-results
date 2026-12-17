# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. A link between g1 and g3 looked promising in the exploration part. It did not hold up on the held-out part, so it may be chance or too weak to detect. The data shows no confirmed structure in row order, in the categorical columns, or in g2 and logn.

## Confirmed (0)

## Failed confirmation (3)

- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.46e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 2.09e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 2.56e-02)
