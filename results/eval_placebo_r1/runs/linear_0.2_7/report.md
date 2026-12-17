# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. Two candidates passed the exploration threshold, but neither held on the held-out data. The two targeted follow-up tests also found nothing. The data is consistent with independent columns and random row order. This does not prove that no weak structure exists, only that none was detected here.

## Confirmed (0)

## Failed confirmation (2)

- S5: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.22e-02)
- S14: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 3.63e-02)
