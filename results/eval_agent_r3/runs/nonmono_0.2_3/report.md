# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. A possible link between g3 and g1 was strong in the exploration data. It did not hold up on the held-out part, where it was weaker and not significant, so it may be chance. The other tests showed no reliable structure in row order, in the categorical or integer columns, or in the clustering. The data is consistent with mostly independent columns, though a weak g3–g1 link can't be ruled out.

## Confirmed (0)

## Failed confirmation (2)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 7.96e-02)
- F27: sort_by(bins=20,by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.23e-02)
