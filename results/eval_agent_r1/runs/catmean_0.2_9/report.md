# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. Two exploration results suggested a link between g3 and cat, but neither held on the held-out data, so they are most likely chance. The survey and focused search found no reliable evidence of row-order structure, cluster structure, or dependence between the other columns. The data is consistent with mostly independent columns. This does not rule out small effects that this sample was too small to detect.

## Confirmed (0)

## Failed confirmation (2)

- S12: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 5.25e-01)
- F28: sort_by(bins=4,by=['g3'],keep=['cat']) | permute_column(col=cat) (held-out p = 5.88e-01)
