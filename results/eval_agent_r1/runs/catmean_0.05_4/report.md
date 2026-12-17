# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one lead, a link between the category column and g1, did not hold on the held-out data. The follow-up tests did not strengthen it. The data is consistent with independent columns and no row-order structure, within what these tests could detect. Weaker effects cannot be ruled out.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['cat'],keep=['g1']) | permute_column(col=cat) (held-out p = 3.69e-01)
