# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a real joint dependence among the three continuous columns g1, g2 and g3. Each is predicted by clusters formed from the other two. It is not visible in single-column sorts, so it is probably nonlinear or an interaction. The data does not show any link of cat, int or logn to this structure, and it shows no row-order structure. The tests do not say what form the g1/g2/g3 relationship takes.

## Confirmed (4)

### F27: cluster(k=4,keep=['g3', 'logn', 'int', 'cat'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Grouping rows by their g1 and g2 values gives groups that make the other columns compress better. The follow-up tests show the gain comes from g3, not from the other columns.

- origin: focused
- exploration: 330.2 bits saved, p = 7.96e-102
- held-out: 131.2 bits saved, z = 10.75, p = 5.89e-27 (threshold 2.50e-03)

### F29: cluster(k=4,keep=['g3'],on=['g1', 'g2', 'cat']) | permute_columns(cols=['g1', 'g2', 'cat'])

Grouping rows by g1, g2 and cat together also predicts g3. This is the same g1/g2-to-g3 link, seen with cat added to the grouping, and cat does not appear to add to it.

- origin: focused
- exploration: 45.0 bits saved, p = 2.27e-11
- held-out: 23.4 bits saved, z = 4.10, p = 4.21e-05 (threshold 2.50e-03)

### F31: cluster(k=4,keep=['g3'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Rows with similar g1 and g2 values have similar g3 values. This is the strongest and cleanest finding. The link is not visible in simple one-column sorts, so it is probably nonlinear or a joint relation.

- origin: focused
- exploration: 289.4 bits saved, p < 1e-300
- held-out: 101.9 bits saved, z = 20.78, p = 6.33e-96 (threshold 2.50e-03)

### F33: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

Grouping rows by g1 and g3 predicts g2. This is the same three-way dependence among g1, g2 and g3, seen from the other direction.

- origin: focused
- exploration: 184.8 bits saved, p = 3.70e-223
- held-out: 25.7 bits saved, z = 4.67, p = 3.03e-06 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
