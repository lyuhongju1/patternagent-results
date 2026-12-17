# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, grouping rows by the three Gaussian-like columns seemed to predict the category column. That link did not hold on the held-out part, so it may be chance. The data show no reliable evidence of structure among the columns or along the row order. Links involving the other columns (the skewed one and the integer one) looked absent or weak. The study was small, so a weak real effect cannot be ruled out.

## Confirmed (0)

## Failed confirmation (2)

- S23: cluster(k=2,keep=['cat', 'logn', 'int'],on=['g1', 'g2', 'g3']) | permute_columns(cols=['g1', 'g2', 'g3']) (held-out p = 1.23e-01)
- F27: cluster(k=2,keep=['cat'],on=['g1', 'g2', 'g3']) | permute_columns(cols=['g1', 'g2', 'g3']) (held-out p = 7.17e-01)
