# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One cluster-based candidate passed the exploration threshold, but it did not hold on the held-out part, so it is most likely chance. The follow-up tests did not isolate it to any single column or pair of columns. The data shows no reliable row-order structure and no reliable links between columns, beyond what shuffling produces. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['g3', 'int', 'logn'],on=['g2', 'g1', 'cat']) | permute_columns(cols=['g2', 'g1', 'cat']) (held-out p = 8.92e-01)
