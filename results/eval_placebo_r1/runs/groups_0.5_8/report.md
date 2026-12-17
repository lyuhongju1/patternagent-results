# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. One candidate, a possible link between g3 and g2, passed the exploration threshold but did not hold on the held-out data. The targeted follow-ups (g2 by cat, int by logn) found nothing. The data looks like largely independent columns with no row-order structure. This is not proof that no structure exists, because only a small number of tests was run.

## Confirmed (0)

## Failed confirmation (1)

- S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.00e+00)
