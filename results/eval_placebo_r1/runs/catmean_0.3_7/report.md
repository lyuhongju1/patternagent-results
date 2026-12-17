# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. Two survey candidates, both involving g3, failed on the held-out part. The follow-up tests found nothing either. The data look like independent columns in random row order. This does not rule out weak structure that these tests were too coarse or too few to detect.

## Confirmed (0)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.46e-01)
- S11: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 2.27e-02)
