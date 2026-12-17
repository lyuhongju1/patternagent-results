# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The exploration part suggested a link between g1 and g3. On held-out data it saved bits in the same direction but weakly, and it did not reach the significance bar. The whole-table sort by g1 did not hold up at all. The data does not give reliable evidence of any structure. The g1–g3 link stays a lead that would need more data to settle.

## Confirmed (0)

## Failed confirmation (4)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.00e+00)
- S17: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.54e-01)
- F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 1.01e-01)
