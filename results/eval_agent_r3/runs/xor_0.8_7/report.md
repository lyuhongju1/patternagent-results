# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed result is that logn, g1 and g2 jointly define row groups that are linked to cat, int and g3. The two confirmed findings are the same signal at two cluster counts. The analysis does not identify which of cat, int or g3 drives the link, or the shape of the link. We found no evidence of row-order structure. The other survey results were not significant.

## Confirmed (2)

### F27: cluster(k=3,keep=['cat', 'int', 'g3'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

When rows are grouped into three clusters based on logn, g1 and g2, the remaining columns (cat, int, g3) become more compressible than when those three columns are shuffled together. So the rows form groups in logn/g1/g2 space, and the groups are tied to cat, int or g3. The test does not say which of those columns carries the link.

- origin: focused
- exploration: 117.0 bits saved, p = 1.64e-16
- held-out: 53.6 bits saved, z = 4.68, p = 2.86e-06 (threshold 5.00e-03)

### F28: cluster(k=6,keep=['cat', 'int', 'g3'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

The same link holds with six clusters on logn, g1 and g2. The cluster grouping again predicts cat, int and g3 better than shuffled data does. This supports the same finding rather than adding a separate one.

- origin: focused
- exploration: 72.3 bits saved, p = 2.63e-07
- held-out: 71.1 bits saved, z = 3.16, p = 1.56e-03 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
