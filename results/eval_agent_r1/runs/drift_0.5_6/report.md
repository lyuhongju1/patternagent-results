# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part suggested that rows are not exchangeable, with the signal mainly in one of the normal-like columns (g3) and possibly in g2. Neither result held on the held-out part, so these are best treated as chance findings or as effects too weak to confirm. The data shows no reliable links between columns and no reliable row-order structure. The tests were few, so a weak real effect cannot be ruled out.

## Confirmed (0)

## Failed confirmation (2)

- F29: select(cols=['g3']) | permute_rows (held-out p = 3.08e-01)
- F31: select(cols=['g2', 'g3']) | permute_rows (held-out p = 8.39e-01)
