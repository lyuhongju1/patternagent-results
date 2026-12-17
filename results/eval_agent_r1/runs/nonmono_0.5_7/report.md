# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g1 and g3 are linked, and it held on held-out data. The other candidates did not reach confirmation on held-out data. They were the same g1–g3 link tested in other forms, and their held-out results were in the same direction but weaker. I found no evidence that g2, logn, int or cat are related to the other columns or to row order. This analysis did not characterise the shape of the g1–g3 link, for example whether it is linear or nonlinear.

## Confirmed (1)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, the g1 values form a smoother, more compressible sequence than when g3 is shuffled. The link held on the held-out data.

- origin: focused
- exploration: 88.0 bits saved, p = 2.88e-33
- held-out: 36.9 bits saved, z = 6.76, p = 1.35e-11 (threshold 2.50e-03)

## Failed confirmation (3)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.23e-01)
- F27: select(cols=['g1', 'g3']) > sort_by(bins=20,by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
