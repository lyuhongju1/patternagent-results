# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate link between g1 and int passed the exploration threshold but did not hold on the held-out part, so it is most likely chance. The other survey tests showed nothing reliable: no row-order structure, no clear links among the numeric columns, and no group structure from cat or int. The data looks like largely independent columns.

## Confirmed (0)

## Failed confirmation (1)

- F28: sort_by(by=['g1'],keep=['int']) | permute_column(col=int) (held-out p = 1.00e+00)
