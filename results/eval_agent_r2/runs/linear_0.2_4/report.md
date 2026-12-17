# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. A link between g1 and g3 looked strong in the exploration part, but it did not hold on the held-out part, so it may be chance or too weak to establish. The data shows no confirmed structure in row order, in the categorical or integer columns, or in the other column pairs. Any g1-g3 relationship would need fresh data to settle.

## Confirmed (0)

## Failed confirmation (3)

- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.78e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 5.54e-01)
- F28: sort_by(bins=8,by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 5.23e-01)
