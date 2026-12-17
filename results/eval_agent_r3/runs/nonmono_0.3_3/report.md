# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. Candidate links between g1 and g3 looked promising in the exploration part but did not hold on the held-out part, so they may be chance. The data shows no reliable structure from the tests run. This does not rule out weak effects that these tests couldn't detect.

## Confirmed (0)

## Failed confirmation (3)

- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.23e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.05e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 8.31e-01)
