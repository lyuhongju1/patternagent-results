# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: the category column is linked to g3, so g3 differs between categories. The three confirmed findings appear to be views of that same link. Not confirmed: row-order structure, and links of g1, g2, logn and int to the other columns. The wider cluster-based signals did not hold up in the held-out data. The tests did not show how g3 differs across categories, only that it does.

## Confirmed (3)

### S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

When rows are ordered by g3, the category column becomes more predictable than in shuffled data. The category is linked to the value of g3.

- origin: survey
- exploration: 115.0 bits saved, p = 1.05e-159
- held-out: 16.2 bits saved, z = 3.76, p = 1.72e-04 (threshold 1.67e-03)

### F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3)

When rows are grouped by category, g3 values within a group are more alike than in shuffled data. This fits the category shifting g3, for example through different typical levels per group.

- origin: focused
- exploration: 88.8 bits saved, p = 9.06e-50
- held-out: 25.4 bits saved, z = 4.92, p = 8.63e-07 (threshold 1.67e-03)

### F28: cluster(k=2,keep=['cat'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Rows split into two groups by their g3, logn and g1 values. The category labels line up with those groups more than chance. This is probably the same category-g3 link seen from another angle.

- origin: focused
- exploration: 64.4 bits saved, p = 6.34e-82
- held-out: 16.8 bits saved, z = 4.97, p = 6.73e-07 (threshold 1.67e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 4.28e-03)
- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 9.23e-02)
