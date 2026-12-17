# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate from the survey, a possible link between g2 and int, did not hold on the held-out data. My follow-up tests did not support it either. The data look like unstructured columns with no reliable links between them and no row-order structure. This does not rule out weak effects that these tests were too coarse or too few to detect.

## Confirmed (0)

## Failed confirmation (1)

- S9: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
