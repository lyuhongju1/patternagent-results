# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is a link between g1 and g3. Other leads did not survive: g2 varying with cat, a g3-logn link, and a joint g3 link to g1 and g2 did not confirm. No row-order structure was established.

## Confirmed (1)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, the g1 column becomes more compressible than when g3 is shuffled. So g1 changes systematically with g3. The result held on the held-out data. The test does not show the form of the link.

- origin: survey
- exploration: 31.6 bits saved, p = 2.67e-07
- held-out: 23.6 bits saved, z = 5.88, p = 3.99e-09 (threshold 5.00e-03)

## Failed confirmation (1)

- F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g3']) (held-out p = 3.68e-02)
