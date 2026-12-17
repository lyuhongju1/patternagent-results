# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows at most a faint row-order effect that is not clearly reproducible. No convincing links were found between the category, integer, or numeric columns. The data looks mostly unstructured. Only a few targeted follow-up tests were run, so weak structure could still be missed.

## Confirmed (1)

### S1: identity | permute_rows

The rows in their given order compressed slightly differently from shuffled row orders, which hints at a weak dependence on row position. In exploration the direction was the opposite of the held-out part, and the held-out gain is small and not strong on its own. Treat this as a tentative signal, not an established ordering effect.

- origin: survey
- exploration: 268.9 bits saved, p = 2.56e-24
- held-out: 106.7 bits saved, z = 5.34, p = 9.23e-08 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
