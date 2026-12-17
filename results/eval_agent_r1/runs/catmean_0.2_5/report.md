# Pattern report (table)

Tests run on the exploration part: 27 (26 survey, 1 focused). Candidate threshold p < 3.70e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one lead was a possible link between cat and g3. It did not hold on the held-out part, so it may be chance. The data show no reliable structure in row order, in links between columns, or in clusters. I can't rule out a small effect.

## Confirmed (0)

## Failed confirmation (1)

- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.07e-01)
