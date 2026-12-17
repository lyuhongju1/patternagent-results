# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a link between the integer column and the skewed positive column, did not hold on the held-out data. The other survey hints did not reach significance. Row order showed nothing in any single column. The data looks consistent with independent columns, within what these tests could detect.

## Confirmed (0)

## Failed confirmation (2)

- S19: sort_by(by=['int'],keep=['logn']) | permute_column(col=int) (held-out p = 1.00e+00)
- F33: sort_by(by=['int'],keep=['logn']) | permute_column(col=int) (held-out p = 1.00e+00)
