# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. One candidate, a link between g1 and cat, passed the exploration threshold but did not hold on the held-out data. My follow-up tests found nothing either: cat against the continuous columns, and int against g3 and logn. The data looks like mostly independent columns with no row-order structure. I can't rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['g1'],keep=['cat']) | permute_column(col=g1) (held-out p = 1.23e-01)
