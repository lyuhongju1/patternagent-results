# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate came out of the survey: clustering on int, cat and g1 seemed to help compress g3, logn and g2. On the held-out data it did not hold up. Follow-up tests pointed at g1 as the driver, with a possible link to g3 and g2, but those were weaker and did not pass the stricter threshold. The data is consistent with mostly independent columns and no row-order structure. A weak g1 link to g3 or g2 cannot be ruled out, but this data does not support it.

## Confirmed (0)

## Failed confirmation (1)

- S23: cluster(k=2,keep=['g3', 'logn', 'g2'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 1.85e-01)
