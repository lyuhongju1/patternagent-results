# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested that g3 differs by cat, but that did not hold on the held-out part, so it may be chance. I found no evidence of row-order structure. I also found no evidence that g1, g2 or logn depend on cat. The data looks consistent with independent columns, as far as these tests can tell.

## Confirmed (0)

## Failed confirmation (2)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 5.54e-01)
- S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 1.00e+00)
