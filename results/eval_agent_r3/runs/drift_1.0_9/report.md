# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part showed strong row-order structure, which came from g3 alone. It did not reappear in the held-out part, so it is not supported as a real pattern. It may reflect something specific to the exploration rows. No other test passed the bar. The data is consistent with independent columns and no order structure, and the held-out result does not support any pattern.

## Confirmed (0)

## Failed confirmation (2)

- S1: identity | permute_rows (held-out p = 1.00e+00)
- F29: select(cols=['g3']) | permute_rows (held-out p = 1.00e+00)
