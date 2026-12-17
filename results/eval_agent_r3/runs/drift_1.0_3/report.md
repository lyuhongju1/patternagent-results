# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested that row order matters, mainly through g3, where neighbouring values seem to be related. On the held-out part, both candidates saved bits in the same direction, but neither passed the significance threshold. The order structure may be real but weak, and these data cannot establish it. No link between columns, and no link between cat or int and the other columns, was found.

## Confirmed (0)

## Failed confirmation (2)

- S1: identity | permute_rows (held-out p = 6.15e-02)
- F30: select(cols=['g3']) | permute_rows (held-out p = 3.41e-02)
