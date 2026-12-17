# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One survey result, linking groups of rows defined by int, cat and g1 to the g3, logn and g2 columns, looked promising in the exploration part. It did not hold on the held-out part. My follow-ups suggested that any such link was spread across g3 and g2 and was weak. The data is consistent with mostly independent columns and no row-order structure. A weak link cannot be ruled out, but this analysis does not support it.

## Confirmed (0)

## Failed confirmation (1)

- S23: cluster(k=2,keep=['g3', 'logn', 'g2'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 1.85e-01)
