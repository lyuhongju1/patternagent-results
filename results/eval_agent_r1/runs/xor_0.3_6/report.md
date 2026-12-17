# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The one candidate was a hint of row-order structure in the whole table, and it did not hold on the held-out part. The follow-up tests pointed weakly at the skewed positive column, but none of them passed the corrected threshold. The data is consistent with independent rows and weak or absent links between columns. These tests found no reliable pattern.

## Confirmed (0)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 9.54e-01)
