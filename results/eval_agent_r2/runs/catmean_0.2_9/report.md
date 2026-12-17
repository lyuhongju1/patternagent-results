# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The one promising lead was a link between g3 and cat, seen in the exploration part. It did not hold on the held-out part, so it is most likely chance. The data show no reliable row-order structure and no reliable links between columns in these tests. This doesn't rule out weak effects that these tests were too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S12: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 5.25e-01)
