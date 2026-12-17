# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Only one weak candidate was confirmed: a possible link between g3 and the other columns. It is tentative, and I could not tie it to a specific column pair. The targeted checks of g2 against g1 and g3, and of logn against int, found nothing. The other survey hits had negative or negligible compression gains. The data is mostly consistent with independent columns and no row-order structure.

## Confirmed (1)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting the rows by g3 made the table compress somewhat better than it did after g3 was shuffled against the other columns. This hints at a weak link between g3 and at least one other column. The held-out part showed the same direction of effect, but only weakly. The columns involved are unclear, and the result should be treated as tentative.

- origin: survey
- exploration: 114.6 bits saved, p = 1.07e-06
- held-out: 52.5 bits saved, z = 2.87, p = 4.08e-03 (threshold 5.00e-03)

## Failed confirmation (1)

- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.32e-01)
