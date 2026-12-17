# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate was a possible link between the category column and g1. It did not hold on the held-out data, so it may be chance. The rest of the exploration showed nothing clear: no solid links between columns, no clear row-order structure, and no clear clusters. The data is consistent with mostly independent columns. A weak link between category and g1 cannot be ruled out, but this data does not support it.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['cat'],keep=['g1']) | permute_column(col=cat) (held-out p = 3.69e-01)
