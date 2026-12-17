# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was a possible link between g1 and the category label. It did not hold on the held-out data, where it was weaker and not significant. It may be chance, or a weak effect this sample size can't settle. The data show no reliable row-order structure and no reliable links among the other columns. Nothing here can be called a real pattern.

## Confirmed (0)

## Failed confirmation (2)

- S19: sort_by(by=['g1'],keep=['cat']) | permute_column(col=g1) (held-out p = 1.23e-01)
- F28: sort_by(bins=8,by=['g1'],keep=['cat']) | permute_column(col=cat) (held-out p = 1.23e-01)
