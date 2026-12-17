# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The strongest exploration signal was a link between the category column and g3. It did not hold on the held-out data, so it may have been chance or a weak effect we can't verify. The other tests showed no evidence of row-order structure or of links among the remaining columns.

## Confirmed (0)

## Failed confirmation (2)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 5.54e-01)
- S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 1.00e+00)
