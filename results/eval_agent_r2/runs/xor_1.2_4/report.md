# Pattern report (table)

Tests run on the exploration part: 34 (26 survey, 8 focused). Candidate threshold p < 2.94e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The main structure is that g1 depends on the joint behaviour of g3 and g2. This was confirmed on held-out data. A broader grouping on logn, g3 and g2 was also confirmed, and it appears to come from the same g1 link. The data show no clear dependence of cat, int or logn on the others, and no row-order structure. The exact functional form of the g1 relationship was not determined, and the variant that adds logn to the clustering was not confirmed.

## Confirmed (2)

### S26: cluster(k=4,keep=['g1', 'int', 'cat'],on=['logn', 'g3', 'g2']) | permute_columns(cols=['logn', 'g3', 'g2'])

Grouping rows by their combined values of logn, g3 and g2 sorts g1, int and cat into groups that compress better than shuffled data. The held-out data repeats this. The follow-up tests suggest that g1 drives most of the effect, and that the g3 and g2 pairing is the main source, not logn.

- origin: survey
- exploration: 85.4 bits saved, p = 1.81e-07
- held-out: 37.6 bits saved, z = 2.99, p = 2.78e-03 (threshold 3.33e-03)

### F32: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Rows that group together by their joint g3 and g2 values also have similar g1 values. The link is very strong and holds in the held-out data. Neither g3 nor g2 showed it alone in the sorting tests, so g1 seems to depend on the two together, probably through a nonlinear or interaction relationship. The exact form was not identified.

- origin: focused
- exploration: 325.3 bits saved, p < 1e-300
- held-out: 105.9 bits saved, z = 21.72, p = 1.25e-104 (threshold 3.33e-03)

## Failed confirmation (1)

- F28: cluster(k=4,keep=['g1'],on=['logn', 'g3', 'g2']) | permute_columns(cols=['logn', 'g3', 'g2']) (held-out p = 1.54e-01)
