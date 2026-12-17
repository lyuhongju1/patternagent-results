# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One confirmed finding: g2 depends jointly on g1 and g3. Two broader cluster results that included logn were not confirmed on held-out data. They added nothing beyond the g1 and g3 link. No evidence was found for row-order structure, or for links involving cat, int or logn. The exact functional form of the g2 relation was not determined.

## Confirmed (1)

### F30: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

g2 is tied to g1 and g3 taken together. Rows grouped by similar (g1, g3) values have more similar g2 values than a shuffle would give. The link did not show up in single-column sorts, so it is probably an interaction or a region effect in the (g1, g3) plane, not a simple trend in either column alone. The held-out part reproduced it. This test does not show the exact shape of the relation.

- origin: focused
- exploration: 122.6 bits saved, p = 3.07e-75
- held-out: 21.2 bits saved, z = 4.04, p = 5.27e-05 (threshold 3.33e-03)

## Failed confirmation (2)

- S26: cluster(k=4,keep=['int', 'cat', 'g2'],on=['g1', 'logn', 'g3']) | permute_columns(cols=['g1', 'logn', 'g3']) (held-out p = 9.23e-02)
- F27: cluster(k=4,keep=['g2'],on=['g1', 'logn', 'g3']) | permute_columns(cols=['g1', 'logn', 'g3']) (held-out p = 4.31e-01)
