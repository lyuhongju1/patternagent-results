# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is that g2 is linked to g1 and g3 jointly. All four findings are versions of this one relationship. The data shows no sign of row-order structure, and int, logn and cat show no link to the other columns. The exact functional form of the g2 link was not worked out. I did not test it beyond k-means grouping, so I can't say whether it is a shift in level, a change in spread, or something else.

## Confirmed (4)

### S26: cluster(k=4,keep=['int', 'g2', 'logn'],on=['g1', 'cat', 'g3']) | permute_columns(cols=['g1', 'cat', 'g3'])

Rows grouped by similarity in g1, cat and g3 give int, g2 and logn that compress better than after shuffling. The follow-up tests show that g2 accounts for this, and that g1 and g3 drive it.

- origin: survey
- exploration: 91.6 bits saved, p = 2.28e-09
- held-out: 42.9 bits saved, z = 3.47, p = 5.17e-04 (threshold 2.50e-03)

### F27: cluster(k=4,keep=['int', 'g2', 'logn'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

Grouping rows by g1 and g3 alone makes int, g2 and logn compress much better than shuffles. The gain comes from g2. int and logn showed no link to g1 and g3 when tested on their own.

- origin: focused
- exploration: 354.6 bits saved, p = 5.18e-185
- held-out: 172.1 bits saved, z = 6.70, p = 2.03e-11 (threshold 2.50e-03)

### F28: cluster(k=4,keep=['g2'],on=['g1', 'cat', 'g3']) | permute_columns(cols=['g1', 'cat', 'g3'])

Grouping rows by g1, cat and g3 makes g2 compress better than shuffles. Adding cat does not help beyond g1 and g3.

- origin: focused
- exploration: 90.7 bits saved, p = 4.21e-46
- held-out: 25.0 bits saved, z = 4.44, p = 8.84e-06 (threshold 2.50e-03)

### F31: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

g2 depends on g1 and g3 together. Rows grouped by their g1 and g3 values have more similar g2 values than shuffled rows do. The pairwise sorts did not detect this, so the link is probably not a simple monotone trend. It may be a joint or interaction effect, for example in g2's level or spread.

- origin: focused
- exploration: 425.3 bits saved, p < 1e-300
- held-out: 131.3 bits saved, z = 23.32, p = 2.62e-120 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
