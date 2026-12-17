# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. One candidate linked g1 to clusters built from cat, g3 and g2. It passed the exploration threshold but did not hold on the held-out data, so it is probably a chance result. The other survey tests showed nothing clear: no row-order structure, and no reliable links between columns. The data looks like independent columns, at least for the structures I tested.

## Confirmed (0)

## Failed confirmation (1)

- F27: cluster(k=4,keep=['g1'],on=['cat', 'g3', 'g2']) | permute_columns(cols=['cat', 'g3', 'g2']) (held-out p = 1.00e+00)
