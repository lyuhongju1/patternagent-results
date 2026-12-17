# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 are linked to one another. The strongest link is between g3 and g2, and g1 adds less. The data shows no sign that cat, int or logn relate to anything, and no sign of structure in row order. Two single-column sort results did not hold on held-out data, so they are not reported. The tests show that the links exist. They do not show their exact functional form or any causal direction.

## Confirmed (6)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than it does after shuffling g2. So g2 is related to the other columns, and the link holds on held-out data.

- origin: survey
- exploration: 394.9 bits saved, p = 2.42e-75
- held-out: 113.0 bits saved, z = 3.85, p = 1.20e-04 (threshold 1.25e-03)

### S9: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, g1 becomes more predictable. So g1 and g3 are linked.

- origin: survey
- exploration: 143.2 bits saved, p = 4.74e-106
- held-out: 54.8 bits saved, z = 10.12, p = 4.53e-24 (threshold 1.25e-03)

### S11: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

When rows are ordered by g3, g2 becomes more predictable. So g2 and g3 are linked, and this is the strongest link found.

- origin: survey
- exploration: 230.3 bits saved, p < 1e-300
- held-out: 94.1 bits saved, z = 16.95, p = 1.77e-64 (threshold 1.25e-03)

### S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

When rows are ordered by g1, g2 becomes more predictable. So g1 and g2 are linked, and the link is weaker than the one between g2 and g3.

- origin: survey
- exploration: 116.9 bits saved, p = 2.27e-87
- held-out: 24.8 bits saved, z = 3.93, p = 8.37e-05 (threshold 1.25e-03)

### F27: sort_by(bins=6,by=['g3', 'g1'],keep=['g2']) | permute_column(col=g2)

Ordering rows by g3 and then coarsely by g1 makes g2 predictable. This is consistent with g2 depending mainly on g3, with g1 adding little.

- origin: focused
- exploration: 237.4 bits saved, p < 1e-300
- held-out: 88.5 bits saved, z = 14.04, p = 9.07e-45 (threshold 1.25e-03)

### F28: sort_by(bins=6,by=['g1', 'g3'],keep=['g2']) | permute_column(col=g2)

Ordering rows by g1 and then g3 also makes g2 predictable, but the gain is smaller than when g3 comes first. This again points to g3 as the main driver of g2.

- origin: focused
- exploration: 150.9 bits saved, p = 1.11e-178
- held-out: 32.3 bits saved, z = 5.75, p = 9.00e-09 (threshold 1.25e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 4.07e-03)
- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
