# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

At most one weak, tentative link involving g1 survived confirmation. Targeted checks of cat with g3 and int with g2 showed nothing. The rest of the data looks like independent columns with no row-order structure. The link between g1 and the other columns is not well characterised.

## Confirmed (1)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Sorting the rows by g1 lets the table compress slightly better than it does after shuffling g1. This points to a weak link between g1 and the other columns. The held-out gain was small and its own p-value was not strong, so treat this as tentative. It does not show which column g1 is linked to.

- origin: survey
- exploration: 88.2 bits saved, p = 2.68e-05
- held-out: 54.9 bits saved, z = 3.34, p = 8.35e-04 (threshold 5.00e-03)

## Failed confirmation (1)

- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
