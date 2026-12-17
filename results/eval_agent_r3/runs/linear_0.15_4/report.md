# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a possible link between g3 and g1, did not hold on the held-out data and did not reproduce in the reverse direction. The data looks consistent with independent columns, with no detectable row-order structure and no link between the categorical or integer columns and the continuous ones. Weak effects below what this test budget can detect cannot be ruled out.

## Confirmed (0)

## Failed confirmation (1)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.85e-01)
