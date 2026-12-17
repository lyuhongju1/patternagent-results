# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, g2 looked related to g3, and perhaps to g1 and logn. On the held-out part those links did not reach significance: the direction was the same but weak. That is suggestive at most, not established. The categorical and integer columns and the row order showed no structure. The data are consistent with mostly independent columns, with at most a weak dependence of g2 on g3 and g1 that would need more data to settle.

## Confirmed (0)

## Failed confirmation (2)

- S16: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.23e-01)
- F27: sort_by(bins=4,by=['g1', 'g3'],keep=['g2']) | permute_columns(cols=['g2']) (held-out p = 5.75e-02)
