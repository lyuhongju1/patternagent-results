# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The candidates from the survey did not hold up on the held-out data. The targeted follow-ups also showed no link between the columns. The data is consistent with independent columns and no meaningful row-order structure. This does not rule out weak effects that this sample was too small to detect.

## Confirmed (0)

## Failed confirmation (3)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.54e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 4.31e-01)
