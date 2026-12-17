# Pattern report (table)

Tests run on the exploration part: 27 (26 survey, 1 focused). Candidate threshold p < 3.70e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration data hinted at a link between the category column and g3, but it did not hold on the held-out data. It is most likely chance. The other columns showed no reliable links or row-order structure. The data is consistent with independent columns.

## Confirmed (0)

## Failed confirmation (2)

- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.07e-01)
- F27: sort_by(by=['cat'],keep=['g3', 'logn']) | permute_column(col=cat) (held-out p = 1.00e+00)
