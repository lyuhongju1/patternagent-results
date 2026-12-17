# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The one candidate that reached confirmation, a link between g3 and g1, did not hold on the held-out part. The survey and my two follow-ups showed no reliable dependence between columns and no row-order structure. The apparent signals, such as logn varying with cat and the g1-g2 link, did not replicate. The data looks like independent columns. This does not rule out weak effects that this sample size could not detect.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 7.96e-02)
