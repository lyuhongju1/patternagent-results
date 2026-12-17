# Pattern report (table)

Tests run on the exploration part: 37 (26 survey, 11 focused). Candidate threshold p < 2.70e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g1 is linked to the joint structure of g3 and g2, and the link was confirmed on held-out data. It was not visible from g3 or g2 alone, or from a split into two clusters, so it is likely nonlinear. The wider cluster signals involving logn, int and cat did not confirm. I found no evidence of structure along row order, and no confirmed link for cat, int or logn. The exact functional form was not identified.

## Confirmed (2)

### F33: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_column(col=g1)

When rows are grouped into four clusters by their g3 and g2 values together, g1 is much more similar within a group than expected by chance. g1 depends on the joint position of g3 and g2. This held on the held-out data.

- origin: focused
- exploration: 326.8 bits saved, p < 1e-300
- held-out: 104.9 bits saved, z = 16.88, p = 6.28e-64 (threshold 2.50e-03)

### F36: cluster(k=8,keep=['g1'],on=['g3', 'g2']) | permute_column(col=g1)

With a finer split into eight clusters on g3 and g2, g1 again groups strongly by cluster. This supports a real, probably nonlinear, link between g1 and the combination of g3 and g2. It also held on the held-out data.

- origin: focused
- exploration: 145.9 bits saved, p = 2.64e-136
- held-out: 49.6 bits saved, z = 11.42, p = 3.21e-30 (threshold 2.50e-03)

## Failed confirmation (2)

- S26: cluster(k=4,keep=['g1', 'int', 'cat'],on=['logn', 'g3', 'g2']) | permute_columns(cols=['logn', 'g3', 'g2']) (held-out p = 2.78e-03)
- F28: cluster(k=4,keep=['g1'],on=['logn', 'g3', 'g2']) | permute_columns(cols=['logn', 'g3', 'g2']) (held-out p = 1.54e-01)
