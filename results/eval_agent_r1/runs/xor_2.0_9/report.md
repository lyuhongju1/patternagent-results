# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 depend on each other jointly. Grouping rows on any two of them makes the third more compressible, and this held on held-out data. The dependence is probably nonlinear or a variance link rather than a simple pairwise one. The weaker finding that involved int did not hold up on held-out data. I found no reliable links involving cat, int or logn. Row order showed no clear structure. The tests did not pin down the exact form of the g1, g2 and g3 relationship.

## Confirmed (4)

### F30: cluster(k=4,keep=['g1', 'cat', 'logn'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Rows grouped by similarity in g3 and g2 also have more predictable g1, cat and logn than shuffled data does. The gain comes from g1, since cat and logn showed nothing separately.

- origin: focused
- exploration: 667.3 bits saved, p < 1e-300
- held-out: 142.7 bits saved, z = 12.84, p = 9.99e-38 (threshold 1.67e-03)

### F31: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Grouping rows by g3 and g2 makes g1 much more compressible. So g1 is tied to the joint behaviour of g3 and g2, and this holds on the held-out data.

- origin: focused
- exploration: 680.5 bits saved, p < 1e-300
- held-out: 160.3 bits saved, z = 31.22, p = 5.14e-214 (threshold 1.67e-03)

### F32: cluster(k=4,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

Grouping rows by g3 and g1 makes g2 much more compressible. This fits a three-way dependence among g1, g2 and g3. The data alone doesn't show whether the link is nonlinear or a variance relation.

- origin: focused
- exploration: 864.5 bits saved, p < 1e-300
- held-out: 317.4 bits saved, z = 69.46, p < 1e-300 (threshold 1.67e-03)

### F33: cluster(k=4,keep=['g3'],on=['g2', 'g1']) | permute_columns(cols=['g2', 'g1'])

Grouping rows by g2 and g1 makes g3 more predictable. Together with the other findings, this says the three continuous columns depend on each other jointly.

- origin: focused
- exploration: 720.3 bits saved, p < 1e-300
- held-out: 246.6 bits saved, z = 43.24, p < 1e-300 (threshold 1.67e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g1', 'cat', 'logn'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 6.15e-02)
- F27: cluster(k=4,keep=['g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.12e-02)
