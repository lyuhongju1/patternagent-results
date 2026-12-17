# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No findings were confirmed. Row-order structure appeared in the exploration part, and the focused search traced it to g3. Neither result held on the held-out part, so it is probably a feature of that sample and not a real pattern. The cross-column tests were weak and never reached the significance bar. Overall the data show no reliable structure beyond what shuffling would produce.

## Confirmed (0)

## Failed confirmation (2)

- S1: identity | permute_rows (held-out p = 1.00e+00)
- F29: select(cols=['g3']) | permute_rows (held-out p = 1.00e+00)
