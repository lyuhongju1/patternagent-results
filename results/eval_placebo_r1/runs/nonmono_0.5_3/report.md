# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. Two survey candidates did not hold on the held-out part. The tests found no reliable links between columns and no row-order structure. The data looks like independent columns. Only a few targeted follow-ups were run, so weak effects could still be missed.

## Confirmed (0)

## Failed confirmation (2)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.15e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 6.53e-02)
