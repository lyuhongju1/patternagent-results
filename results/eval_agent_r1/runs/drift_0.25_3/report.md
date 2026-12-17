# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a link between the small-integer column and the skewed positive column, did not hold on the held-out part, so it is most likely chance. Single-column row-order checks and the other cross-column checks showed nothing clear. The data looks consistent with independent columns, though weak effects that these tests could not detect cannot be ruled out.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['int'],keep=['logn']) | permute_column(col=int) (held-out p = 1.00e+00)
