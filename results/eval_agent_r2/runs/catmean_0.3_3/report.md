# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The exploration part suggested that g3 differs by category, and that g3 has a non-uniform shape. On the held-out part the category link did not hold up. The g3 shape result saved bits there, but it did not meet the confirmation criteria. A weak link between logn and g2 did not survive the correction for multiple tests. The data show no reliable row-order structure and no reliable links among the other columns.

## Confirmed (0)

## Failed confirmation (3)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 4.08e-03)
- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.32e-01)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.64e-01)
