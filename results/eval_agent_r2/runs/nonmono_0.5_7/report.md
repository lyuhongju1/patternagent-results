# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One confirmed finding: g1 and g3 are linked. The same link, tested from the g1 side, did not hold up on held-out data. No link to g2, logn, int or cat was confirmed, and no row-order structure was found. The shape of the g1-g3 link is not characterised.

## Confirmed (1)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, the g1 values form a more regular sequence than they do after g3 is shuffled. This held on the held-out data. The tests do not say whether the link is a trend, a curve or a change in spread.

- origin: focused
- exploration: 88.0 bits saved, p = 2.88e-33
- held-out: 36.9 bits saved, z = 6.76, p = 1.35e-11 (threshold 2.50e-03)

## Failed confirmation (3)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.23e-01)
- F28: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_columns(cols=['g1']) (held-out p = 1.00e+00)
