# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The row-order signal in the exploration part, which came mainly from g3, did not reappear in the held-out part. It is therefore not supported as a real pattern. It may have been a feature of that segment only, or a chance result. The survey and the single-column tests found no reliable links between columns and no other order structure. The data show no pattern that held up.

## Confirmed (0)

## Failed confirmation (2)

- S1: identity | permute_rows (held-out p = 1.00e+00)
- F29: select(cols=['g3']) | permute_rows (held-out p = 1.00e+00)
