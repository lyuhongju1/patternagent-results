# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested a link between g3 and cat, but it did not hold on the held-out part. The data is consistent with no detectable structure among the columns or in the row order. The g3–cat link is only a lead and would need more data to settle.

## Confirmed (0)

## Failed confirmation (3)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.15e-01)
- S16: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.15e-01)
- F27: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 3.48e-01)
