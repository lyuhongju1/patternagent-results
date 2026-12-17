# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a link between g3 and g1, was strong in the exploration part but did not hold on the held-out part. The data show no reliable structure beyond what independent columns would give. The g3-g1 link may be real but weak, or it may be chance. The other links I checked (g2, cat, int, logn, row order) showed nothing either.

## Confirmed (0)

## Failed confirmation (1)

- S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
