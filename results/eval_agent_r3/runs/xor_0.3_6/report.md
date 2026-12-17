# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was a row-order signal across the whole table. It did not hold on the held-out data, so it is probably chance. The follow-up hinted that the signal sat in the logn column, but that hint did not clear the corrected threshold and was never confirmed. Links between columns and order effects in the other columns were weak or absent. This data shows no reliable structure beyond what shuffling produces.

## Confirmed (0)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 9.54e-01)
