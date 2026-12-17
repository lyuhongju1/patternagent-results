# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The exploration part suggested a link between the category column and g3. That link did not hold up on the held-out part, where it was weaker and not distinguishable from chance. A hint of a link between logn and g2 did not pass the corrected threshold. Row order showed no structure, and g1 looked independent of the other columns. The data show no reliable structure beyond what shuffles produce. The cat-g3 lead is only a candidate that would need more data.

## Confirmed (0)

## Failed confirmation (3)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 4.08e-03)
- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.32e-01)
- F28: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.64e-01)
