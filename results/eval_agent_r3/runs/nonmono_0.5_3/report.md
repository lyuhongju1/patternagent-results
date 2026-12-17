# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The exploration part suggested a link between g1 and g3, but it did not hold up on the held-out part. It pointed the same way there, with weaker and only borderline evidence, so it may be a weak real effect or a chance result. It is not established. No other column pair, group structure or row-order structure showed anything. The data is consistent with mostly independent columns. A larger sample would be needed to settle the g1-g3 question.

## Confirmed (0)

## Failed confirmation (3)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.15e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 6.53e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_columns(cols=['g3']) (held-out p = 4.52e-02)
