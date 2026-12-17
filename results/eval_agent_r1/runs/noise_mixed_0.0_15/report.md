# Pattern report (table)

Tests run on the exploration part: 27 (26 survey, 1 focused). Candidate threshold p < 3.70e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One survey result, a link between g2 and int, passed the exploration threshold. It did not hold on the held-out part, and a follow-up from the int side did not support it, so it is most likely chance. The data show no evidence of row-order structure, and no reliable dependence between columns. This does not prove the columns are independent. The tests were few, and weak or nonlinear effects could have gone undetected.

## Confirmed (0)

## Failed confirmation (1)

- S9: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
