# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Summary: the only confirmed structure is a dependence between g1 and g3, seen in both directions and holding on held-out data. Not confirmed: the g2 and int link, the g3 sort with all columns kept, and any effect of row order, cat, logn or clusters. This is not evidence that those are absent.

## Confirmed (3)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. This means g1 is tied to at least one other column, and the g3 link below is the likely source.

- origin: survey
- exploration: 207.4 bits saved, p = 9.17e-23
- held-out: 93.7 bits saved, z = 3.18, p = 1.45e-03 (threshold 2.00e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the g1 values follow a smooth pattern that disappears if g3 is shuffled. g1 and g3 are linked.

- origin: survey
- exploration: 231.5 bits saved, p < 1e-300
- held-out: 103.7 bits saved, z = 20.64, p = 1.26e-94 (threshold 2.00e-03)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

The link also shows up in the other direction. When rows are ordered by g1, the g3 values are more predictable than when g3 is shuffled. The dependence between g1 and g3 is mutual.

- origin: focused
- exploration: 161.2 bits saved, p = 3.30e-125
- held-out: 25.9 bits saved, z = 5.17, p = 2.30e-07 (threshold 2.00e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S13: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
