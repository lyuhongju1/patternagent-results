# Pattern report (table)

Tests run on the exploration part: 34 (26 survey, 8 focused). Candidate threshold p < 2.94e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed structure: g2 is determined in part by g1 and g3 jointly, through a nonlinear, region-based relationship. It does not show up in g1 or g3 on their own. logn, cat and int showed no confirmed link to anything, and row order showed nothing. I did not pin down the exact functional form of the g1–g3 link for g2. The tests only show that grouping by position in the g1–g3 plane captures it.

## Confirmed (4)

### S26: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Rows that group together on g3, logn and g1 also have more similar g2, cat and int values than shuffling would give. The follow-up tests show that g2 accounts for this. cat and int add nothing detectable.

- origin: survey
- exploration: 202.9 bits saved, p = 1.69e-46
- held-out: 70.1 bits saved, z = 5.35, p = 8.76e-08 (threshold 2.50e-03)

### F27: cluster(k=4,keep=['g2'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows by their g3, logn and g1 values sorts g2 into groups with distinct values. This is the g2 part of the broader result, and it comes from g3 and g1, not logn.

- origin: focused
- exploration: 113.8 bits saved, p = 2.04e-79
- held-out: 27.7 bits saved, z = 5.15, p = 2.62e-07 (threshold 2.50e-03)

### F30: cluster(k=4,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

g2 depends on g1 and g3 together. When rows are grouped by where they sit in the g1–g3 plane, g2 is much more regular within each group than chance allows. Neither g1 nor g3 alone showed this in the survey, so the link is joint and nonlinear. Splitting into just two groups did not capture it.

- origin: focused
- exploration: 473.1 bits saved, p < 1e-300
- held-out: 159.3 bits saved, z = 34.49, p = 1.20e-260 (threshold 2.50e-03)

### F33: cluster(k=8,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

A finer split of the g1–g3 plane into more regions again shows g2 tied to position in that plane. This supports the g1–g3 link for g2. The coarser split gave the larger gain, so the finer split is not an improvement.

- origin: focused
- exploration: 247.6 bits saved, p < 1e-300
- held-out: 42.2 bits saved, z = 7.20, p = 6.06e-13 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
