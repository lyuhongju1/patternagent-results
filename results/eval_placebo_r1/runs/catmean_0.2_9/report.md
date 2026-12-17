# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a possible link between g3 and cat, did not hold on the held-out data. The follow-up tests found nothing either. The data is consistent with independent columns and no row-order structure. This does not rule out weak effects that these tests were too coarse or too few to detect.

## Confirmed (0)

## Failed confirmation (1)

- S12: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 5.25e-01)
