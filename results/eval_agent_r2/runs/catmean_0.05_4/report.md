# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate, a link between the category column and g1, looked promising in exploration but did not hold on the held-out part, so it is most likely chance. Row-order structure and the other column links showed nothing reliable. The data is consistent with mostly independent columns and no row-order structure, though small effects could remain below what this sample can detect.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['cat'],keep=['g1']) | permute_column(col=cat) (held-out p = 3.69e-01)
