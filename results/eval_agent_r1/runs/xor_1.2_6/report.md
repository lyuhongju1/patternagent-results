# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g2 is strongly tied to the joint position of g1 and g3, and this was confirmed on held-out data. logn showed no link to the g1–g3 groups or to g2. Row order showed nothing. The effects of cat and int were weak or absent. I did not characterise the exact shape of the g2 dependence.

## Confirmed (2)

### F27: cluster(k=4,keep=['g2', 'logn'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

The same g1–g3 grouping also helps when g2 and logn are compressed together. Separate tests showed that g2 carries the effect and logn adds nothing, so this finding is the g2 finding restated rather than a second pattern.

- origin: focused
- exploration: 423.1 bits saved, p < 1e-300
- held-out: 92.5 bits saved, z = 15.95, p = 2.68e-57 (threshold 5.00e-03)

### F29: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

Grouping rows by where they sit in the g1–g3 plane sorts g2 into distinct groups. Within a group g2 is much more regular than it is across the whole table. g2 therefore depends on the joint position of g1 and g3, and this held on the held-out data.

- origin: focused
- exploration: 544.1 bits saved, p < 1e-300
- held-out: 156.1 bits saved, z = 29.46, p = 9.58e-191 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
