# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate, a link between the category column and g3, passed the corrected threshold on the exploration data. It did not hold on the held-out data, so it is most likely chance. The data looks like mostly independent columns with no row-order structure. Weak hints involving the ordinal column int were not significant. This does not rule out small effects that this sample was too small to detect.

## Confirmed (0)

## Failed confirmation (1)

- F27: sort_by(by=['g3'],keep=['cat']) | permute_column(col=cat) (held-out p = 5.67e-01)
