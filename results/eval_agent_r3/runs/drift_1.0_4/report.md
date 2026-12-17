# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was row-order structure in g3, which was strong in exploration. On the held-out part it saved bits in the same direction but did not reach significance, so it stays unconfirmed. It may be real but weak, and I can't call it established. The other survey hints did not hold up. The apparent link between logn and g3 disappeared under a test that shuffled the two columns together. The other columns showed no clear row-order structure, and I found no reliable dependence between columns. The data look mostly like independent, unordered columns.

## Confirmed (0)

## Failed confirmation (1)

- F27: select(cols=['g3']) | permute_rows (held-out p = 6.15e-02)
