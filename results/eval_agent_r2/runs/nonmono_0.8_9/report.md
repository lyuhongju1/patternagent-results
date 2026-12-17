# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The only confirmed structure is a dependence between g1 and g3, and it holds in both directions. The tests did not show the shape of the link. The other candidates failed on held-out data. These were the single-column sort effects and the hint that cat relates to the g1-g3 pair. No reliable links were found for g2, logn, int or cat, or for row order.

## Confirmed (2)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

g1 and g3 are linked. When rows are ordered by g1, the g3 values form a smoother, more compressible sequence than they do after g1 is shuffled. This held on the held-out data.

- origin: survey
- exploration: 209.7 bits saved, p = 1.29e-216
- held-out: 31.2 bits saved, z = 5.32, p = 1.06e-07 (threshold 2.00e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

The same g1-g3 link shows from the other side. When rows are ordered by g3, the g1 values become much more compressible than they do after g3 is shuffled. This held on the held-out data, so the dependence goes both ways.

- origin: focused
- exploration: 282.7 bits saved, p < 1e-300
- held-out: 77.1 bits saved, z = 16.57, p = 1.08e-61 (threshold 2.00e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- F28: sort_by(by=['g1'],keep=['g3', 'cat']) | permute_columns(cols=['g1', 'g3']) (held-out p = 1.00e+00)
