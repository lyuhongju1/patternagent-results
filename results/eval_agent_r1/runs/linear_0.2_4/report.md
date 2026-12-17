# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The apparent link between g1 and g3 in the exploration part did not hold on the held-out part, so it is most likely chance. The survey and the focused search found no reliable row-order structure and no reliable links between columns. The data is consistent with independent columns. A weak g1-g3 relation cannot be ruled out, but this data gives no support for one.

## Confirmed (0)

## Failed confirmation (3)

- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.78e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 5.54e-01)
- F28: sort_by(bins=20,by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.69e-01)
