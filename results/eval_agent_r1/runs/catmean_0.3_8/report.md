# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The exploration part suggested that g3 differs across cat levels and that g3's marginal distribution is non-normal. Neither held up on the held-out part, so both may be chance. The data show no reliable row-order structure and no reliable link between columns. The weak hint of a link between int and g1 never reached significance.

## Confirmed (0)

## Failed confirmation (3)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.15e-01)
- S16: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.15e-01)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_columns(cols=['g3']) (held-out p = 5.54e-01)
