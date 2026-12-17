# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one solid structure: g3 varies by category in cat. Sorting by g3 also compresses, but that mostly reflects g3's own distribution. The cluster-based results and the broader cat-sorted result did not hold on held-out data. No links were found between cat and g2 or logn, and none for int or g1. No row-order structure was found.

## Confirmed (2)

### S6: sort_by(by=['g3']) | permute_column(col=g3)

After sorting by g3, the table compresses better than when g3 is shuffled. This is expected from sorting a column with a smooth spread of values. It mostly reflects g3's own distribution and is weak evidence of a link to other columns. It did hold on the held-out data.

- origin: survey
- exploration: 304.8 bits saved, p = 5.00e-33
- held-out: 103.4 bits saved, z = 5.19, p = 2.08e-07 (threshold 2.00e-03)

### S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

The g3 values depend on the category in cat. Rows sorted by category have g3 values that compress better than when the category labels are shuffled. So the categories differ in their typical g3 level or spread. This held on the held-out data.

- origin: survey
- exploration: 197.3 bits saved, p < 1e-300
- held-out: 39.2 bits saved, z = 7.14, p = 9.33e-13 (threshold 2.00e-03)

## Failed confirmation (3)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 9.27e-03)
- S25: cluster(k=4,keep=['int', 'cat', 'g1'],on=['g2', 'logn', 'g3']) | permute_columns(cols=['g2', 'logn', 'g3']) (held-out p = 3.38e-01)
- S26: cluster(k=4,keep=['g2', 'logn', 'g3'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 6.46e-01)
