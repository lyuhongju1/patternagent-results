# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 depend on each other. g3 is the strongest hub, linked to both g1 and g2 and to the pair jointly. g1 and g2 are also linked to each other. Single-column sorts of g1 and g3 were not confirmed on held-out data. The columns cat, int and logn showed no link to anything, and there was no row-order structure. This does not show the form of the dependence or whether it is causal.

## Confirmed (6)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than it does after shuffling g2. This means g2 is linked to the other columns, which fits the g1/g2/g3 dependence seen elsewhere.

- origin: survey
- exploration: 394.9 bits saved, p = 2.42e-75
- held-out: 113.0 bits saved, z = 3.85, p = 1.20e-04 (threshold 1.25e-03)

### S9: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, g1 becomes more predictable, so g1 and g3 are linked.

- origin: survey
- exploration: 143.2 bits saved, p = 4.74e-106
- held-out: 54.8 bits saved, z = 10.12, p = 4.53e-24 (threshold 1.25e-03)

### S11: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

When rows are ordered by g3, g2 becomes more predictable, so g2 and g3 are linked. This is the strongest of the pairwise links.

- origin: survey
- exploration: 230.3 bits saved, p < 1e-300
- held-out: 94.1 bits saved, z = 16.95, p = 1.77e-64 (threshold 1.25e-03)

### S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

When rows are ordered by g1, g2 becomes more predictable, so g1 and g2 are linked. The effect is smaller than the g3 links.

- origin: survey
- exploration: 116.9 bits saved, p = 2.27e-87
- held-out: 24.8 bits saved, z = 3.93, p = 8.37e-05 (threshold 1.25e-03)

### F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Ordering by g3 makes the g1 and g2 pair compress better than a shuffle that moves the pair together while keeping their mutual relationship. So g3 explains something about the pair beyond what g1 and g2 share with each other.

- origin: focused
- exploration: 299.0 bits saved, p < 1e-300
- held-out: 75.5 bits saved, z = 14.02, p = 1.13e-44 (threshold 1.25e-03)

### F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3)

Shuffling g3 alone destroys the compression gain seen when rows are sorted by g3 and g1 and g2 are kept. So g3 is jointly tied to g1 and g2.

- origin: focused
- exploration: 298.7 bits saved, p < 1e-300
- held-out: 75.3 bits saved, z = 12.09, p = 1.17e-33 (threshold 1.25e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 4.07e-03)
- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
