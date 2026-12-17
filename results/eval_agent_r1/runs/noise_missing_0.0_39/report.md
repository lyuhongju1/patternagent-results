# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The two candidates, both a link between g1 and int, did not hold on the held-out part. They were most likely chance findings from the exploration data. The data shows no reliable structure in row order, in the links between columns, or in the categorical columns. This does not rule out weak effects that these tests were too weak to detect.

## Confirmed (0)

## Failed confirmation (2)

- S13: sort_by(by=['g1'],keep=['int']) | permute_column(col=g1) (held-out p = 1.00e+00)
- F28: sort_by(bins=5,by=['g1'],keep=['int']) | permute_column(col=int) (held-out p = 1.00e+00)
