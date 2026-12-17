# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. In the exploration part, rows clustered on g1, logn and g3 seemed to line up with g2, but that did not hold up on the held-out part. It is a lead and not a finding. The row-order tests and the single-column sorts showed nothing. The data looks mostly like independent columns, with no reliable structure found.

## Confirmed (0)

## Failed confirmation (2)

- S26: cluster(k=4,keep=['int', 'cat', 'g2'],on=['g1', 'logn', 'g3']) | permute_columns(cols=['g1', 'logn', 'g3']) (held-out p = 9.23e-02)
- F27: cluster(k=4,keep=['g2'],on=['g1', 'logn', 'g3']) | permute_columns(cols=['g1', 'logn', 'g3']) (held-out p = 4.31e-01)
