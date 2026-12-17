# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The one candidate was a link in which sorting by g3 helped compress g1. It passed the exploration threshold but did not hold on the held-out data. It was probably a chance result. The data shows no reliable structure in row order, in links between columns, or in group structure. This does not rule out weak effects that these few tests couldn't detect.

## Confirmed (0)

## Failed confirmation (2)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.85e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 3.08e-01)
