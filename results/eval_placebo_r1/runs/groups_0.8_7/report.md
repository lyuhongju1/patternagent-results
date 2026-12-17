# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

One result was confirmed: a possible weak link between g1 and g3. The compression gain on held-out data was negligible, so its practical size is doubtful. The other survey candidates did not replicate. The data shows no clear evidence of row-order structure or of dependence involving the categorical columns.

## Confirmed (1)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting rows by g1 and looking at g3 passed the held-out check against a shuffle of g1. This suggests a link between g1 and g3. The held-out compression gain was essentially nil, so the link is weak or of an unclear kind, and the result should be treated with caution.

- origin: survey
- exploration: 80.0 bits saved, p = 1.74e-35
- held-out: 53.0 bits saved, z = 10.53, p = 5.97e-26 (threshold 2.00e-03)

## Failed confirmation (4)

- S3: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 6.81e-03)
- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.55e-01)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.05e-02)
- S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2) (held-out p = 6.91e-03)
