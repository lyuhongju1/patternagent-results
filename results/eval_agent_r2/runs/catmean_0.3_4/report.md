# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. In the exploration part, a link between cat and the g columns, mainly g3, looked strong. None of the candidates held up on the held-out part, so it may be a chance finding or too weak to detect with this much data. The data shows no reliable evidence of dependence among the columns or of row-order structure. The cat–g3 link is a lead that would need more data to settle.

## Confirmed (0)

## Failed confirmation (3)

- S23: cluster(k=2,keep=['cat', 'logn', 'int'],on=['g1', 'g2', 'g3']) | permute_columns(cols=['g1', 'g2', 'g3']) (held-out p = 1.23e-01)
- F28: cluster(k=2,keep=['cat'],on=['g1', 'g2', 'g3']) | permute_columns(cols=['g1', 'g2', 'g3']) (held-out p = 7.17e-01)
- F30: cluster(k=2,keep=['cat'],on=['g3']) | permute_columns(cols=['g3']) (held-out p = 1.85e-01)
