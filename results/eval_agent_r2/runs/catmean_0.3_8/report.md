# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The exploration part suggested that g3 differs across cat levels, but this did not hold on the held-out part, so it may be chance. No row-order structure and no links among the other columns were found. The data is consistent with mostly independent columns, though weak effects could be missed.

## Confirmed (0)

## Failed confirmation (3)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.15e-01)
- S16: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.15e-01)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3) (held-out p = 3.69e-01)
