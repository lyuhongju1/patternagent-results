# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a confirmed link between g2 and g3, seen in both directions. A joint g2 link with g1 and g3 was also confirmed, but it is probably driven by g3. The separate g2–g1 link did not hold up on the held-out data. The tests found no evidence of structure in row order, and none involving int, cat or logn. The tests do not show what form the g2–g3 relation takes, for example whether it is linear or a link in the spread.

## Confirmed (4)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 makes the whole table more compressible than a shuffle of g2 does. So g2 is linked to at least one other column.

- origin: survey
- exploration: 82.4 bits saved, p = 1.27e-05
- held-out: 75.5 bits saved, z = 5.92, p = 3.27e-09 (threshold 2.00e-03)

### S21: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

When rows are ordered by g2, g3 becomes smoother and more predictable. This means g2 and g3 are related.

- origin: survey
- exploration: 47.1 bits saved, p = 3.85e-16
- held-out: 31.0 bits saved, z = 5.12, p = 3.03e-07 (threshold 2.00e-03)

### F27: sort_by(by=['g2'],keep=['g1', 'g3']) | permute_column(col=g2)

Ordering by g2 makes g1 and g3 together more compressible than a shuffle of g2 does. The held-out gain was smaller than in exploration, and g3 probably accounts for most of it.

- origin: focused
- exploration: 75.0 bits saved, p = 2.44e-30
- held-out: 17.9 bits saved, z = 3.33, p = 8.65e-04 (threshold 2.00e-03)

### F28: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Ordering rows by g3 makes g2 more compressible than a shuffle of g3 does. The g2–g3 link therefore shows up in both directions.

- origin: focused
- exploration: 58.3 bits saved, p = 2.75e-23
- held-out: 35.2 bits saved, z = 6.33, p = 2.47e-10 (threshold 2.00e-03)

## Failed confirmation (1)

- S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2) (held-out p = 8.24e-03)
