# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The exploration part hinted at a link between g1 and g3, but it did not hold on the held-out part. The data gives no reliable evidence of structure beyond what shuffling produces. The g1-g3 link is not established and may be chance. The other columns (g2, logn, int, cat) and the row order showed no convincing patterns.

## Confirmed (0)

## Failed confirmation (2)

- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.23e-02)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 7.00e-01)
