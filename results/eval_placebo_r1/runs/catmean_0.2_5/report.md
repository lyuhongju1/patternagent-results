# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The one candidate, a link between cat and g3, did not hold on the held-out data. My follow-up tests on logn with g1 and int with g3 also showed nothing. The data looks like independent columns with no row-order structure. I can't rule out weak effects that this sample was too small to detect.

## Confirmed (0)

## Failed confirmation (1)

- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.07e-01)
