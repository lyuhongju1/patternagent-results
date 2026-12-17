# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a real link between the group structure of (logn, g1, g2) and the columns cat, int and g3. It holds on held-out data and at two cluster counts. It does not say which of cat, int or g3 drives the link, or what shape the link takes. The survey found no sign of row-order structure, and no clear effect of cat alone. The weak sorting signals on g1 did not reach significance.

## Confirmed (2)

### F27: cluster(k=3,keep=['cat', 'int', 'g3'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

When rows are grouped into three clusters by their logn, g1 and g2 values, the cat, int and g3 columns compress better than when those three columns are shuffled as a block against the others. So the (logn, g1, g2) group a row belongs to carries information about its cat, int and g3 values. The result held on the held-out data.

- origin: focused
- exploration: 117.0 bits saved, p = 1.64e-16
- held-out: 53.6 bits saved, z = 4.68, p = 2.86e-06 (threshold 5.00e-03)

### F28: cluster(k=6,keep=['cat', 'int', 'g3'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

The same link appears with six clusters instead of three. Grouping rows by logn, g1 and g2 makes cat, int and g3 more predictable than the shuffle does. This held on the held-out data and shows the finding does not depend on the exact cluster count.

- origin: focused
- exploration: 72.3 bits saved, p = 2.63e-07
- held-out: 71.1 bits saved, z = 3.16, p = 1.56e-03 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
