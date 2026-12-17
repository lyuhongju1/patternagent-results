# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a link between the integer column and the skewed positive column, did not hold on the held-out part, so it is probably chance. The row-order signal in the survey could not be traced to any single column. The data is consistent with mostly independent columns, though weak effects could be missed with this sample size.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['int'],keep=['logn']) | permute_column(col=int) (held-out p = 1.00e+00)
