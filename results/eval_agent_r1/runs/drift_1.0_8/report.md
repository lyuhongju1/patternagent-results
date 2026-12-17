# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was row-order structure in g3. It was very strong in the exploration part. On the held-out part it saved bits in the same direction but did not meet the confirmation bar, so it stays unconfirmed. It is a lead worth following up, not an established pattern. The other columns showed no row-order structure, and the survey found no convincing links between columns or group structure. The data is mostly consistent with independent columns and no row-order effects, apart from the unconfirmed g3 lead.

## Confirmed (0)

## Failed confirmation (1)

- F30: select(cols=['g3']) | permute_rows (held-out p = 1.30e-02)
