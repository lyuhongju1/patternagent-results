# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a link between int and logn, did not hold on the held-out data. The follow-up tests on the exploration data also found nothing. The data looks like independent columns with no structure that these tests could detect. This does not rule out weak effects that these tests lack the power to see.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['int'],keep=['logn']) | permute_column(col=int) (held-out p = 1.00e+00)
