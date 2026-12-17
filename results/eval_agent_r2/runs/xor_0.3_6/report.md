# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The one candidate was a row-order signal across the whole table. It did not hold on the held-out data. The follow-up tests pointed weakly at the skewed column logn, but that result did not clear the multiple-testing threshold. The other columns showed no reliable row-order or cross-column structure. The data is consistent with independent columns in no particular order. A weak row-order effect in logn is possible but unsupported.

## Confirmed (0)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 9.54e-01)
