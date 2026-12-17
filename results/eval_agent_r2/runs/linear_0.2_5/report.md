# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed on held-out data. A link between g1 and g3 looked strong in exploration. Held-out data showed only weak or inconsistent support, and none of the candidates passed the confirmation criteria. The data gave no reliable evidence of structure in the other columns or in row order. The g1–g3 link is unconfirmed and may be a chance result.

## Confirmed (0)

## Failed confirmation (4)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.92e-01)
- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.00e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 6.77e-03)
- F28: sort_by(bins=16,by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 4.00e-01)
