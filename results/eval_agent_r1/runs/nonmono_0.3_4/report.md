# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate was a link between g3 and g1. It looked strong in the exploration data but did not hold on the held-out part, so it may be chance. The data show no reliable structure among the columns, and none in the row order. A weak g3-g1 link is not ruled out, but it is not supported.

## Confirmed (0)

## Failed confirmation (1)

- S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
