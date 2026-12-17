# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The apparent link between g2 and int appeared in the exploration part but did not hold on the held-out part, so it is most likely chance. The survey found no reliable row-order structure and no reliable links among the other columns. The data is consistent with mostly independent columns, though weak effects below what this sample size can detect cannot be ruled out.

## Confirmed (0)

## Failed confirmation (2)

- S9: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
- F28: sort_by(bins=8,by=['g2'],keep=['int']) | permute_column(col=int) (held-out p = 1.00e+00)
