# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a possible link between g3 and g1, was strong in the exploration part but did not hold on the held-out part. The data is consistent with mostly independent columns and no row-order structure. This does not prove there is no weak g3 and g1 link. It only means the evidence was not enough to confirm one.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 7.96e-02)
