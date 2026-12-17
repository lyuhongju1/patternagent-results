# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three columns g1, g2 and g3 are linked to one another, and the g2-g3 link is the strongest. The g1-g2 link also holds after g3 is coarsely controlled for. We found no evidence that cat, logn or int relate to anything else, or that row order matters. Two single-column ordering results did not confirm on held-out data, so they are not claimed.

## Confirmed (6)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

When rows are ordered by g2, the table compresses better than after shuffling g2. This means g2 is tied to the other columns. The test doesn't say which ones. The other confirmed results point to g1 and g3.

- origin: survey
- exploration: 394.9 bits saved, p = 2.42e-75
- held-out: 113.0 bits saved, z = 3.85, p = 1.20e-04 (threshold 1.25e-03)

### S9: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, neighbouring rows have similar g1 values, and this is lost when g3 is shuffled.

- origin: survey
- exploration: 143.2 bits saved, p = 4.74e-106
- held-out: 54.8 bits saved, z = 10.12, p = 4.53e-24 (threshold 1.25e-03)

### S11: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

g2 and g3 are linked, and this is the strongest link in the data. Ordering by g3 makes g2 much more predictable than it is after g3 is shuffled.

- origin: survey
- exploration: 230.3 bits saved, p < 1e-300
- held-out: 94.1 bits saved, z = 16.95, p = 1.77e-64 (threshold 1.25e-03)

### S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

g1 and g2 are linked. This link is weaker than the ones involving g3. Ordering by g1 makes g2 more predictable.

- origin: survey
- exploration: 116.9 bits saved, p = 2.27e-87
- held-out: 24.8 bits saved, z = 3.93, p = 8.37e-05 (threshold 1.25e-03)

### F27: sort_by(bins=8,by=['g3', 'g1'],keep=['g2']) | permute_columns(cols=['g1', 'g2'])

The g1-g2 link remains after rows are grouped by coarse g3 levels. So g1 and g2 are not related only through their shared dependence on g3.

- origin: focused
- exploration: 241.7 bits saved, p = 8.32e-283
- held-out: 91.0 bits saved, z = 19.31, p = 4.07e-83 (threshold 1.25e-03)

### F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3)

Taken together, g1 and g2 are jointly tied to g3. Ordering by g3 makes the pair compress better than it does when g3 is shuffled.

- origin: focused
- exploration: 298.7 bits saved, p < 1e-300
- held-out: 75.3 bits saved, z = 12.09, p = 1.17e-33 (threshold 1.25e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 4.07e-03)
- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
