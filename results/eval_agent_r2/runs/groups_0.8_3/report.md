# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a confirmed dependence between g2 and g3, seen in both directions and holding on held-out data. A joint effect of g2 with g1 and g3 also held. The g2-g1 link on its own did not confirm, so it is weak or uncertain. No confirmed structure was found for int, cat or logn, or in the row order. The tests do not show the form of the g2-g3 relation, whether linear or not, or whether it is causal.

## Confirmed (4)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 makes the whole table compress better than when g2 is shuffled. So g2 is linked to at least one other column.

- origin: survey
- exploration: 82.4 bits saved, p = 1.27e-05
- held-out: 75.5 bits saved, z = 5.92, p = 3.27e-09 (threshold 2.00e-03)

### S21: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

When rows are sorted by g2, g3 becomes more predictable. g2 and g3 are related.

- origin: survey
- exploration: 47.1 bits saved, p = 3.85e-16
- held-out: 31.0 bits saved, z = 5.12, p = 3.03e-07 (threshold 2.00e-03)

### F27: sort_by(by=['g2'],keep=['g1', 'g3']) | permute_column(col=g2)

Sorting by g2 makes g1 and g3 together compress better than with g2 shuffled. This is consistent with g2 depending on the other two Gaussian-like columns. The g3 link accounts for most of it.

- origin: focused
- exploration: 75.0 bits saved, p = 2.44e-30
- held-out: 17.9 bits saved, z = 3.33, p = 8.65e-04 (threshold 2.00e-03)

### F28: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Sorting by g3 makes g2 more predictable. The g2-g3 link also shows up in this direction.

- origin: focused
- exploration: 58.3 bits saved, p = 2.75e-23
- held-out: 35.2 bits saved, z = 6.33, p = 2.47e-10 (threshold 2.00e-03)

## Failed confirmation (1)

- S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2) (held-out p = 8.24e-03)
