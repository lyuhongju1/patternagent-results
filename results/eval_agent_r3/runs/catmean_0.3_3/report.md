# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, g3 appeared to depend on the category column, but this did not hold on the held-out data. The sort-by-g3 result also failed confirmation, though it pointed the same way. The data show no reliable structure beyond what shuffling produces. The leads on g2 and logn and on row order were weak and untested on held-out data. The cat-g3 link may be real but small, and this data cannot establish it.

## Confirmed (0)

## Failed confirmation (3)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 4.08e-03)
- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.32e-01)
- F28: sort_by(by=['cat'],keep=['g3', 'g2']) | permute_column(col=cat) (held-out p = 2.46e-01)
