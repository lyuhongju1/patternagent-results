# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g1 and g3 are dependent. The other candidates did not hold on held-out data. These were the same pair tested in a different direction, and a g3 sort on its own. The data showed no evidence of links involving g2, int, logn or cat, and none of row-order structure. This does not prove those links are absent. The test count was small and some of the tests had little power.

## Confirmed (1)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, the g1 values become more compressible than they are after g3 is shuffled. This held on the held-out data. The test shows a dependence but not its exact shape.

- origin: focused
- exploration: 118.9 bits saved, p = 9.70e-82
- held-out: 28.9 bits saved, z = 5.22, p = 1.82e-07 (threshold 2.50e-03)

## Failed confirmation (3)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.15e-01)
- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 6.53e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
