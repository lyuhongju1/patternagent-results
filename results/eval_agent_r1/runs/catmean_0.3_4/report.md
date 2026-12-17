# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. In the exploration part, grouping rows by g1, g2 and g3 seemed to line up with the category column. That link did not hold on the held-out part, so it may be chance. Nothing here supports a link of logn or int to the other columns, or any row-order structure.

## Confirmed (0)

## Failed confirmation (2)

- S23: cluster(k=2,keep=['cat', 'logn', 'int'],on=['g1', 'g2', 'g3']) | permute_columns(cols=['g1', 'g2', 'g3']) (held-out p = 1.23e-01)
- F27: cluster(k=2,keep=['cat'],on=['g1', 'g2', 'g3']) | permute_columns(cols=['g1', 'g2', 'g3']) (held-out p = 7.17e-01)
