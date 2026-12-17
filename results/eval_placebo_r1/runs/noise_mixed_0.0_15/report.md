# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a link between g2 and int, did not hold on the held-out part of the data. The survey's small p-values mostly came with zero or negative compression gains, so I treated them as artefacts. The targeted follow-ups on g1 by cat and g3 by int also showed nothing. I found no row-order structure either. The data looks like independent columns without detectable structure. I ran only a few targeted tests, so weak effects cannot be ruled out.

## Confirmed (0)

## Failed confirmation (1)

- S9: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
