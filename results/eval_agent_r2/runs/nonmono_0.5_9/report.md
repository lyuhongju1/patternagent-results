# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Summary: g3 is dependent on g1, with g2 possibly contributing, and this was confirmed on held-out data. Not confirmed: the g1-sorted tests alone, which failed on held-out data. No evidence of structure involving cat, int, logn or row order. The exact form of the g1-g3 link, and g2's role, remain unresolved.

## Confirmed (3)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table compress better than when g3 is shuffled against the other columns. So g3 is tied to at least one other column, and the tie held on the held-out data.

- origin: survey
- exploration: 112.3 bits saved, p = 1.67e-07
- held-out: 71.6 bits saved, z = 4.53, p = 5.86e-06 (threshold 2.00e-03)

### F28: select(cols=['g1', 'g2', 'g3']) > sort_by(by=['g3']) | permute_column(col=g3)

With only g1, g2 and g3 kept, sorting by g3 gives better compression than when g3 is shuffled. The three Gaussian-like columns are linked through g3. Pair-wise checks pointed mainly to g1 as g3's partner. g2 alone showed no link to g3.

- origin: focused
- exploration: 61.3 bits saved, p = 2.06e-20
- held-out: 23.8 bits saved, z = 4.57, p = 4.79e-06 (threshold 2.00e-03)

### F32: select(cols=['g1', 'g2', 'g3']) > sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Shuffling g1 and g2 together, while keeping them paired with each other, breaks their relationship to g3. The g1/g2 block therefore carries information about g3, and the result held on the held-out data.

- origin: focused
- exploration: 59.5 bits saved, p = 1.35e-18
- held-out: 24.1 bits saved, z = 4.41, p = 1.05e-05 (threshold 2.00e-03)

## Failed confirmation (2)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S19: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
