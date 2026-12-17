# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a link between g3 and the other columns after sorting by g3, did not hold on the held-out data. My follow-up tests found no dependence of logn on int or of g2 on cat. Row order showed no structure. The data is consistent with independent columns and no structure beyond each column's own distribution. I tested only a small set of the possible links, so weak effects could still be present.

## Confirmed (0)

## Failed confirmation (1)

- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 9.23e-02)
