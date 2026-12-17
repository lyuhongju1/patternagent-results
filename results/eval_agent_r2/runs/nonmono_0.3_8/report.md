# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a link between g3 and g1, passed the exploration threshold but did not hold on the held-out data. It also did not appear when tested from the other direction, so it is most likely chance. The data shows no reliable row-order structure and no reliable links among the columns that I could detect. This does not rule out weak effects that these tests lacked power to see.

## Confirmed (0)

## Failed confirmation (1)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.23e-01)
