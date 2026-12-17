# Pattern report (table)

Tests run on the exploration part: 27 (26 survey, 1 focused). Candidate threshold p < 3.70e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a link between g1 and int, did not hold on the held-out part. It had saved no bits even in exploration. The survey and the single focused test found no reliable links between columns and no row-order structure. The columns look largely independent. This does not rule out weak effects that this modest sample with missing values could not detect. A possible g2–g3 link was seen in the survey but did not survive a targeted test.

## Confirmed (0)

## Failed confirmation (1)

- S13: sort_by(by=['g1'],keep=['int']) | permute_column(col=g1) (held-out p = 1.00e+00)
