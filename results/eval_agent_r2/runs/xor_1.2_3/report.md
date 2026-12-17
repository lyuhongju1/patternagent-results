# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one real pattern. g2 depends jointly on g1 and g3, and the link only appears when the two are used together, which suggests an interaction or nonlinear relation. The other three confirmed results are the same pattern seen through broader groupings. The tests found no link from int, cat or logn to the other columns. They found no structure in row order and no single-column links. I did not work out the exact form of the g1 and g3 relation, for example whether it is a product or a distance. These tests also only show that structure exists. They don't show its shape.

## Confirmed (3)

### S26: cluster(k=4,keep=['int', 'g2', 'logn'],on=['g1', 'cat', 'g3']) | permute_columns(cols=['g1', 'cat', 'g3'])

Grouping rows by g1, cat and g3 makes the remaining columns (int, g2, logn) compress better together. Follow-up tests showed that g2 accounts for this. int and logn showed no link of their own. This is the broader survey version of the g2 finding.

- origin: survey
- exploration: 91.6 bits saved, p = 2.28e-09
- held-out: 42.9 bits saved, z = 3.47, p = 5.17e-04 (threshold 3.33e-03)

### F27: cluster(k=4,keep=['g2'],on=['g1', 'cat', 'g3']) | permute_columns(cols=['g1', 'cat', 'g3'])

Grouping rows by g1, cat and g3 together makes g2 more predictable. This is the same g2 link as the g1 and g3 finding, with cat added to the grouping. Cat probably adds no information of its own. It only makes the grouping noisier. This was also confirmed on held-out data.

- origin: focused
- exploration: 90.7 bits saved, p = 4.21e-46
- held-out: 25.0 bits saved, z = 4.44, p = 8.84e-06 (threshold 3.33e-03)

### F33: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

Rows that are close together in g1 and g3 have similar g2 values. This link only shows up when g1 and g3 are considered together. Neither column showed it alone in the tests I ran. That suggests g2 depends on a combination of g1 and g3, an interaction or nonlinear relation. It is the strongest and cleanest finding, and it held on the held-out data.

- origin: focused
- exploration: 425.3 bits saved, p < 1e-300
- held-out: 131.3 bits saved, z = 23.32, p = 2.62e-120 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
