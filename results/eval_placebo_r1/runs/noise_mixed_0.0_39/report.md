# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate that went to confirmation, a cluster-based link between the g1/g2/cat group and the other columns, did not hold on the held-out data. The survey and focused tests found no reliable dependence among the columns and no row-order structure. The data is consistent with independent columns. Weak hints in the exploration part are most likely chance, and I make no claim of structure.

## Confirmed (0)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['g3', 'int', 'logn'],on=['g2', 'g1', 'cat']) | permute_columns(cols=['g2', 'g1', 'cat']) (held-out p = 8.92e-01)
