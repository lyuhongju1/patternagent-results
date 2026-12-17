# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The only candidate was a link between g1 and int in the exploration part. It did not hold on the held-out part, so it is most likely chance. The data shows no reliable structure from the tests run: no dependence between columns, no row-order structure and no clear clusters. The columns look independent of each other. This does not rule out weak effects that these tests were too weak to detect.

## Confirmed (0)

## Failed confirmation (2)

- S13: sort_by(by=['g1'],keep=['int']) | permute_column(col=g1) (held-out p = 1.00e+00)
- F28: sort_by(bins=4,by=['g1'],keep=['int']) | permute_column(col=g1) (held-out p = 1.00e+00)
