# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. Two survey candidates did not hold on the held-out data. The follow-up tests on the apparent links (cat with g3, int with g2, g1 and g3 with g2) found nothing reliable. The data looks like largely independent columns with no detectable row-order structure. This does not rule out weak effects that the test budget and sample size could not detect.

## Confirmed (0)

## Failed confirmation (2)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.23e-01)
