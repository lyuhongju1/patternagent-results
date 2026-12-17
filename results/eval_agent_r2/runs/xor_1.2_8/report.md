# Pattern report (table)

Tests run on the exploration part: 34 (26 survey, 8 focused). Candidate threshold p < 2.94e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: g2 depends jointly on g3 and g1, so g2 behaves differently in different regions of the g3-g1 plane. The other confirmed results are versions of this same finding. Tests that changed only the clustering inputs or the group count found nothing beyond it. The data does not show links of cat, int or logn to the other columns. It also shows no row-order structure and no single-column effects. The exact form of the g2 dependence (mean shift, spread change or interaction) was not determined.

## Confirmed (4)

### S26: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Rows grouped by similarity in g3, logn and g1 give groups that also look alike in g2, cat and int. The follow-up tests show that g2 accounts for this. cat and int did not show a link of their own.

- origin: survey
- exploration: 202.9 bits saved, p = 1.69e-46
- held-out: 70.1 bits saved, z = 5.35, p = 8.76e-08 (threshold 2.50e-03)

### F27: cluster(k=4,keep=['g2'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows by g3, logn and g1 makes g2 more regular within each group. So g2's behaviour depends on where a row sits in the space of those three columns.

- origin: focused
- exploration: 113.8 bits saved, p = 2.04e-79
- held-out: 27.7 bits saved, z = 5.15, p = 2.62e-07 (threshold 2.50e-03)

### F30: cluster(k=4,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

This is the strongest and cleanest finding. Grouping rows by g3 and g1 alone makes g2 much more regular within each group. Leaving out logn made the effect stronger, so logn adds nothing. g2 depends on the joint position of g3 and g1, not on either one alone.

- origin: focused
- exploration: 473.1 bits saved, p < 1e-300
- held-out: 159.3 bits saved, z = 34.49, p = 1.20e-260 (threshold 2.50e-03)

### F34: cluster(k=8,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

With a finer split of rows by g3 and g1, g2 still becomes more regular within groups. This supports a smooth dependence of g2 on the g3-g1 plane. It is not a small set of discrete groups.

- origin: focused
- exploration: 247.6 bits saved, p < 1e-300
- held-out: 42.2 bits saved, z = 7.20, p = 6.06e-13 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
