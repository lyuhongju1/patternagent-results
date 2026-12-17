# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was row-order structure in g3 (neighbouring values resembling each other). It was strong in the exploration part. On the held-out part it saved bits in the same direction but did not reach significance, so it stays a suggestive lead and not an established pattern. A weaker possible link between logn and g3 did not reach the bar for confirmation. The other columns (g1, g2, logn, int, cat) showed no reliable row-order structure or cross-column links in these tests. Based on this data, I can't claim any real pattern. The g3 row-order effect is the one thing worth re-checking on more data.

## Confirmed (0)

## Failed confirmation (1)

- F27: select(cols=['g3']) | permute_rows (held-out p = 6.15e-02)
