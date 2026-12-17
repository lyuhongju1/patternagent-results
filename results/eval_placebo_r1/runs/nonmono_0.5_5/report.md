# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. Two candidates reached the held-out data, and neither held up there. The follow-up tests on g2's dependence on g1 and logn also showed nothing. The data look like independent columns without row-order structure, at least for the tests run. This does not rule out weak or other kinds of structure that these tests could not detect.

## Confirmed (0)

## Failed confirmation (2)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.86e-01)
- S18: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.15e-01)
