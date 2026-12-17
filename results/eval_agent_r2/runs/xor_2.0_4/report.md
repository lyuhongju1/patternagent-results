# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: g1 is tied to the joint position of g3 and g2, and the three confirmed findings are all versions of that link. The earlier broad result that also included logn and int was not confirmed on its own. In exploration, logn, int and cat showed no link to g3 and g2, and row order showed nothing. The tests do not show the form of the g1 relationship, such as linear versus nonlinear, or whether g3 or g2 matters more.

## Confirmed (3)

### F27: cluster(k=4,keep=['g1', 'logn', 'int', 'cat'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

With the other columns (g1, logn, int, cat) kept together, clustering on g3 and g2 groups them much better than shuffles do. Exploration showed that g1 is the column driving this. This held on the held-out data.

- origin: focused
- exploration: 529.8 bits saved, p = 1.17e-300
- held-out: 251.3 bits saved, z = 7.87, p = 3.69e-15 (threshold 2.50e-03)

### F29: cluster(k=4,keep=['g1'],on=['g3', 'cat', 'g2']) | permute_columns(cols=['g3', 'cat', 'g2'])

Clustering on g3, cat and g2 together also groups g1 values, but the effect is weaker than with g3 and g2 alone. Adding cat dilutes the clustering rather than adding signal. This held on the held-out data.

- origin: focused
- exploration: 85.9 bits saved, p = 8.16e-46
- held-out: 24.9 bits saved, z = 4.01, p = 6.19e-05 (threshold 2.50e-03)

### F31: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Rows that fall in the same group when clustered on g3 and g2 have similar g1 values. Shuffling g3 and g2 together, which breaks their link to g1, removes this. So g1 depends on where a row sits in the (g3, g2) plane. This held on the held-out data.

- origin: focused
- exploration: 625.3 bits saved, p < 1e-300
- held-out: 154.7 bits saved, z = 28.69, p = 4.69e-181 (threshold 2.50e-03)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g3', 'cat', 'g2']) | permute_columns(cols=['g3', 'cat', 'g2']) (held-out p = 2.57e-03)
