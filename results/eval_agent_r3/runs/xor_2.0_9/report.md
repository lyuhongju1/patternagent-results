# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 are linked. Any two of them predict the third, and this held on held-out data. The tests do not say what form the link takes. It could be a shared hidden factor or a nonlinear relation. The int, cat and logn columns showed no confirmed link to them or to each other. The row order showed no confirmed structure. The earlier broad signal that included int did not confirm on its own. It was probably the g-column link seen through the clustering.

## Confirmed (4)

### F27: cluster(k=4,keep=['g1', 'cat', 'logn', 'int'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Grouping rows by their g3 and g2 values gives groups that also share similar values in the other columns, mainly g1. Shuffling g3 and g2 together away from the rest of the table removes this. The test does not show which of the kept columns carries the link. The other findings point to g1.

- origin: focused
- exploration: 663.9 bits saved, p < 1e-300
- held-out: 264.8 bits saved, z = 9.53, p = 1.55e-21 (threshold 1.67e-03)

### F31: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Rows with similar g3 and g2 values tend to have similar g1 values. g1 is tied to the pair of g3 and g2, and this held on the held-out data.

- origin: focused
- exploration: 680.5 bits saved, p < 1e-300
- held-out: 160.3 bits saved, z = 31.22, p = 5.14e-214 (threshold 1.67e-03)

### F32: cluster(k=4,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

Rows with similar g3 and g1 values tend to have similar g2 values. This is the same three-way dependence seen from g2's side, and it held on the held-out data.

- origin: focused
- exploration: 864.5 bits saved, p < 1e-300
- held-out: 317.4 bits saved, z = 69.46, p < 1e-300 (threshold 1.67e-03)

### F33: cluster(k=4,keep=['g3'],on=['g2', 'g1']) | permute_columns(cols=['g2', 'g1'])

Rows with similar g2 and g1 values tend to have similar g3 values. The three continuous columns g1, g2 and g3 depend on one another, and this held on the held-out data.

- origin: focused
- exploration: 720.3 bits saved, p < 1e-300
- held-out: 246.6 bits saved, z = 43.24, p < 1e-300 (threshold 1.67e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g1', 'cat', 'logn'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 6.15e-02)
- F30: cluster(k=4,keep=['g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.12e-02)
