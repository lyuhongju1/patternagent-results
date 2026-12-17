# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, row order seemed to matter, mostly through one of the Gaussian-like columns (g3). On the held-out part the same effect pointed the same way but did not reach the required significance, so I treat it as unconfirmed, possibly a weak real order effect. Links between columns were not detected, and neither were order effects in the other columns. The data shows no established structure.

## Confirmed (0)

## Failed confirmation (2)

- S1: identity | permute_rows (held-out p = 6.15e-02)
- F29: select(cols=['g3']) | permute_rows (held-out p = 3.41e-02)
