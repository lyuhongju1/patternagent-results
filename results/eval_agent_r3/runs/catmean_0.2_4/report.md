# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One early signal linking the category column to g3 did not hold on the held-out data, and follow-up tests found nothing supporting it. Row order, links among the continuous columns, and group effects showed no reliable structure. The data is consistent with mostly independent columns, though weak effects could have gone undetected.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 1.30e-01)
