# Pattern report (table)

Tests run on the exploration part: 34 (26 survey, 8 focused). Candidate threshold p < 2.94e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g1 is tied to the joint g3-g2 structure. This is a group-wise or nonlinear dependence, and it held on the held-out data. The wider cluster test that included logn and int was not confirmed, and it was driven by g1 alone. The data showed no evidence that logn, int or cat are involved, and no evidence of row-order structure. The tests do not say what shape the g3-g2 dependence takes or why it exists.

## Confirmed (3)

### F28: cluster(k=4,keep=['g1'],on=['g3', 'cat', 'g2']) | permute_columns(cols=['g3', 'cat', 'g2'])

When rows are grouped into four clusters using g3, cat and g2, g1 becomes easier to compress than when those columns are shuffled together. This is a weaker version of the g3 and g2 finding, so the signal probably comes from g3 and g2. Adding cat does not help.

- origin: focused
- exploration: 85.9 bits saved, p = 8.16e-46
- held-out: 24.9 bits saved, z = 4.01, p = 6.19e-05 (threshold 2.50e-03)

### F30: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Grouping rows into four clusters by their g3 and g2 values puts rows with similar g1 together. Shuffling g3 and g2 together breaks this. So g1 depends on where a row sits in the joint g3-g2 space, not just on one of them separately.

- origin: focused
- exploration: 625.3 bits saved, p < 1e-300
- held-out: 154.7 bits saved, z = 28.69, p = 4.69e-181 (threshold 2.50e-03)

### F34: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_column(col=g1)

The same g3-g2 clustering gives the same gain when only g1 is shuffled. This confirms that the gain comes from the link between g1 and the g3-g2 position, not from the clustering itself.

- origin: focused
- exploration: 625.8 bits saved, p < 1e-300
- held-out: 154.9 bits saved, z = 26.61, p = 5.88e-156 (threshold 2.50e-03)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g3', 'cat', 'g2']) | permute_columns(cols=['g3', 'cat', 'g2']) (held-out p = 2.57e-03)
