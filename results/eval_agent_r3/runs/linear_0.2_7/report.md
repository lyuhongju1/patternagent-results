# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. Two candidates passed the exploration threshold. Both involved a possible link between g1 and g3, but neither held up on the held-out part at the required level. The held-out results leaned the same way as the exploration results, so a weak g1–g3 dependence is possible, but the data does not establish it. The other links I checked showed nothing: cat, int and g2 against the other columns, and the row order. I make no claim of structure in this table.

## Confirmed (0)

## Failed confirmation (2)

- S5: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.22e-02)
- S14: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.63e-02)
