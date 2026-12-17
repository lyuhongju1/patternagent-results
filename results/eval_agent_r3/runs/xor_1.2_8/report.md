# Pattern report (table)

Tests run on the exploration part: 35 (26 survey, 9 focused). Candidate threshold p < 2.86e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed structure: g2 is determined in part by g1 and g3 jointly, through a nonlinear interaction. Neither g1 nor g3 shows the link alone. A split into two groups missed it, while four and eight groups found it. The data shows no evidence that logn, cat or int relate to the other columns, and no evidence of structure in row order. The exact functional form of the g2 link was not identified.

## Confirmed (4)

### S26: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows by their g1, g3 and logn values gives groups in which g2, cat and int compress better than when those columns are shuffled together. The follow-up tests show that g2 carries this link.

- origin: survey
- exploration: 202.9 bits saved, p = 1.69e-46
- held-out: 70.1 bits saved, z = 5.35, p = 8.76e-08 (threshold 2.50e-03)

### F27: cluster(k=4,keep=['g2'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Rows grouped by g1, g3 and logn have more similar g2 values within a group than shuffled data does. This is the g2 part of the broader finding. It is weaker than the g1 and g3 version, so logn probably adds noise to the grouping.

- origin: focused
- exploration: 113.8 bits saved, p = 2.04e-79
- held-out: 27.7 bits saved, z = 5.15, p = 2.62e-07 (threshold 2.50e-03)

### F30: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

g2 depends on g1 and g3 together. Rows grouped by their position in the g1 and g3 plane have similar g2 values within a group. Neither g1 nor g3 shows this link on its own, so the link looks like a nonlinear interaction between them.

- origin: focused
- exploration: 473.7 bits saved, p < 1e-300
- held-out: 160.1 bits saved, z = 27.20, p = 6.14e-163 (threshold 2.50e-03)

### F35: cluster(k=8,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

The g2 link to the g1 and g3 plane persists with a finer grouping, so g2 varies smoothly with position in that plane. It is not just a coarse split into regions.

- origin: focused
- exploration: 247.0 bits saved, p < 1e-300
- held-out: 42.2 bits saved, z = 7.57, p = 3.80e-14 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
